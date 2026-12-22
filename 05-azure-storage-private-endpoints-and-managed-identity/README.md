# Module 05 — Azure Storage : Private Endpoints, Private DNS, Managed Identity & RBAC

## 1. Deux services de stockage, des accès privés

J’ai réutilisé `vm-app` pour accéder à Blob Storage et à Azure Files depuis Linux. Je voulais vérifier trois choses depuis la VM. Le réseau doit l’amener à la bonne adresse privée, Microsoft Entra ID doit authentifier son identité et Azure RBAC doit lui donner les droits nécessaires pour lister les données.

## 2. Architecture déployée

Les flèches pleines suivent les requêtes HTTPS. Les pointillés indiquent les liaisons du réseau virtuel aux zones DNS privées.

```mermaid
flowchart TB
    subgraph VNET["vnet-prod"]
        VM["vm-app · Linux"]
        PE_BLOB["DNS-for-git · 10.10.4.7"]
        PE_FILE["DNS-For-git-files · 10.10.4.8"]
        VM -->|"HTTPS 443"| PE_BLOB
        VM -->|"HTTPS 443"| PE_FILE
    end

    DNS_BLOB["privatelink.blob.core.windows.net"]
    DNS_FILE["privatelink.file.core.windows.net"]

    subgraph STORAGE["stockagegit · accès réseau public désactivé"]
        BLOB["Blob Storage · conteneur-git"]
        FILE["Azure Files · partage-git"]
    end

    VNET -.->|"Liaison DNS"| DNS_BLOB
    VNET -.->|"Liaison DNS"| DNS_FILE
    PE_BLOB -->|"Private Link"| BLOB
    PE_FILE -->|"Private Link"| FILE
```

## 3. Ressources utilisées

| Ressource | Nom ou configuration |
| --- | --- |
| Groupe de ressources | `rg-reseau-lab` |
| Compte de stockage | `stockagegit` · France Central · StorageV2 Standard, LRS |
| Réseau et client Linux | `vnet-prod` · `vm-app` |
| Conteneur Blob | `conteneur-git` |
| Partage Azure Files | `partage-git` |
| Private Endpoint Blob | `DNS-for-git` · `blob` · `10.10.4.7` |
| Private Endpoint Files | `DNS-For-git-files` · `file` · `10.10.4.8` |
| Zones DNS privées | `privatelink.blob.core.windows.net` et `privatelink.file.core.windows.net` |
| Identité utilisée pour les tests | Identité managée de `vm-app` |

## 4. Je ferme l’accès réseau public

J’ai créé `stockagegit` avec la redondance locale LRS, puis j’ai désactivé l’accès réseau public au compte. Quitte à mettre en place des Private Endpoints, autant fermer l’entrée publique. Le compte exige aussi un transfert sécurisé et TLS 1.2 au minimum.

![Paramètres de stockagegit avec l’accès réseau public désactivé, le transfert sécurisé activé et TLS 1.2 au minimum.](../screenshots/05-azure-storage-private-endpoints-and-managed-identity/stockagegit-acces-reseau-public.png)

## 5. Je prépare Blob Storage et Azure Files

Dans le même compte, j’ai créé `conteneur-git` pour les objets Blob et `partage-git` pour les fichiers et les répertoires. J’ai laissé les deux espaces vides pour vérifier que je pouvais les lister depuis la VM.

## 6. Un point de terminaison privé par service

Un Private Endpoint donne une adresse privée à une interface dans le VNet. Azure Private Link relie cette interface à une sous-ressource précise du compte. J’ai configuré `DNS-for-git` pour `blob` et `DNS-For-git-files` pour `file`. Les deux connexions sont approuvées.

![Connexions privées approuvées pour DNS-for-git et DNS-For-git-files.](../screenshots/05-azure-storage-private-endpoints-and-managed-identity/points-de-terminaison-prives.png)

## 7. Je garde les noms de service et je résous en privé

J’ai lié les deux zones DNS privées à `vnet-prod`. Depuis `vm-app`, j’interroge les noms standards du compte avec `nslookup`.

```bash
nslookup stockagegit.file.core.windows.net
nslookup stockagegit.blob.core.windows.net
```

Le `CNAME` de chaque nom standard renvoie vers l’alias `privatelink` du service. Par exemple, `stockagegit.blob.core.windows.net` pointe vers `stockagegit.privatelink.blob.core.windows.net`. Dans la zone privée liée au VNet, l’enregistrement `A` de cet alias donne `10.10.4.7`. Le même mécanisme renvoie `10.10.4.8` pour Files. Azure CLI peut donc garder les noms de service habituels pour ses requêtes HTTPS.

![Depuis vm-app, nslookup suit les alias privatelink et renvoie 10.10.4.8 pour Files et 10.10.4.7 pour Blob.](../screenshots/05-azure-storage-private-endpoints-and-managed-identity/resolution-dns-privee.png)

## 8. Je donne à la VM des droits de lecture

J’ai utilisé la session Azure CLI de l’identité managée de `vm-app`. Azure CLI obtient un jeton Microsoft Entra ID pour Azure Storage sous cette identité. Je peux ainsi effectuer les appels avec des jetons temporaires sans distribuer de clé de compte ni de secret applicatif à la VM.

```mermaid
flowchart TB
    CLI["Azure CLI sur vm-app"] -->|"Identité managée"| ENTRA["Microsoft Entra ID"]
    ENTRA -->|"Jeton OAuth pour Azure Storage"| CLI
    CLI -->|"Requête HTTPS avec le jeton"| ACCOUNT["stockagegit"]
    ACCOUNT -.->|"Contrôle RBAC Blob"| BLOB_ROLE["Storage Blob Data Reader"]
    ACCOUNT -.->|"Contrôle RBAC FileREST"| FILE_ROLE["Storage File Data Privileged Reader"]
```

| Rôle de données attribué à `vm-app` | Portée | Usage dans le lab |
| --- | --- | --- |
| Storage Blob Data Reader · Lecteur des données Blob du stockage | Compte `stockagegit` | Lister les blobs de `conteneur-git` |
| Storage File Data Privileged Reader | Compte `stockagegit` | Lister le contenu de `partage-git` via FileREST avec l’intention `backup` |

Un rôle de gestion comme `Reader` permet de consulter la configuration de la ressource. Pour lister son contenu, je passe par les autorisations du plan de données. J’ai choisi les rôles de lecture adaptés aux deux opérations et limité les attributions au compte du lab. Le rôle Files garde des droits étendus à cette portée. Avec l’intention `backup`, il autorise la lecture indépendamment des ACL sur les fichiers et dossiers des partages du compte.

![Deux rôles de données attribués à l’identité managée de vm-app à la portée du compte de stockage.](../screenshots/05-azure-storage-private-endpoints-and-managed-identity/roles-rbac-vm-app.png)

## 9. Je valide depuis vm-app

### Connectivité TCP vers Blob

```bash
nc -vz stockagegit.blob.core.windows.net 443
```

`nc` vérifie que la connexion TCP peut s’ouvrir sur le port HTTPS `443`. L’option `-v` affiche le résultat détaillé et `-z` limite le test à l’ouverture du port. La connexion à `10.10.4.7:443` aboutit. Je passe ensuite au listage pour vérifier l’authentification et les droits.

### Lecture de la liste des blobs

```bash
az storage blob list \
  --account-name stockagegit \
  --container-name conteneur-git \
  --auth-mode login \
  --output table
```

`az storage blob list` interroge le conteneur choisi avec `--container-name` dans le compte choisi avec `--account-name`. `--auth-mode login` utilise l’identité de la session Azure CLI et `--output table` formate les résultats en tableau. La commande revient à l’invite sans erreur et sans ligne à afficher. Pour une fois, un résultat vide est exactement ce que je voulais.

![Connexion TCP réussie vers le point de terminaison Blob et listage du conteneur vide avec Azure CLI.](../screenshots/05-azure-storage-private-endpoints-and-managed-identity/test-acces-blob.png)

### Lecture du partage avec FileREST

```bash
az storage file list \
  --account-name stockagegit \
  --share-name partage-git \
  --auth-mode login \
  --enable-file-backup-request-intent \
  --output table
```

`az storage file list` liste les fichiers et répertoires à la racine du partage sélectionné par `--share-name`. Je garde la même authentification et le même format de sortie. `--enable-file-backup-request-intent` ajoute l’en-tête `x-ms-file-request-intent: backup` à la requête. Azure Files exige cette intention pour l’accès OAuth aux données via FileREST. Elle permet au service d’évaluer le droit de lecture privilégié du rôle RBAC.

Mon test porte sur l’API FileREST via HTTPS (TCP 443). Un montage SMB, hors du périmètre de ce lab, exposerait le partage comme système de fichiers Linux et utiliserait TCP 445. Ici, le listage du partage vide aboutit et la commande rend la main sans erreur.

![Listage de partage-git via Azure CLI, avec authentification Entra ID et l’option d’intention backup.](../screenshots/05-azure-storage-private-endpoints-and-managed-identity/test-acces-azure-files-rest.png)

| Test depuis `vm-app` | Résultat attendu | Résultat obtenu |
| --- | --- | --- |
| Résolution DNS Files | Alias Private Link et IP privée Files | CNAME vers `stockagegit.privatelink.file.core.windows.net`, puis `10.10.4.8` |
| Résolution DNS Blob | Alias Private Link et IP privée Blob | CNAME vers `stockagegit.privatelink.blob.core.windows.net`, puis `10.10.4.7` |
| Connexion TCP à Blob sur `443` | La connexion au point de terminaison privé s’ouvre | Connexion réussie à `10.10.4.7:443` |
| Listage de `conteneur-git` | Requête autorisée, liste vide | Retour à l’invite sans erreur ni résultat |
| Listage de `partage-git` via FileREST | Requête autorisée, liste vide | Retour à l’invite sans erreur ni résultat |

## 10. Ce que je retiens pour diagnostiquer un accès

Je garde cet ordre de vérification. Je résous le nom, je vérifie la connexion au port, puis je lance une opération sur les données avec l’identité prévue. Cette méthode me donne un point de départ précis pour dépanner le DNS privé, la connectivité, le jeton Entra ou les rôles RBAC.

### Références techniques

- [Private Endpoints et résolution DNS pour Azure Storage](https://learn.microsoft.com/azure/storage/common/storage-private-endpoints)
- [Autorisation des opérations Blob avec Azure CLI](https://learn.microsoft.com/azure/storage/blobs/authorize-data-operations-cli)
- [Authentification OAuth via FileREST et rôles de données Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/authorize-oauth-rest)

[Accueil du portfolio](../README.md)
