# Module 3 · Trois réseaux, un Hub et un Firewall

**Architecture déployée et tests de connectivité réalisés.**

On construit un Hub et deux Spokes dans `rg-Hubspoke`, en France Central. L’objectif est de séparer les environnements, de centraliser le filtrage et de maîtriser le chemin du trafic.

## 1. On sépare les réseaux

Le Hub accueille l’administration et le Firewall. Chaque Spoke possède sa VM et son sous-réseau de travail.

On va ajouter un deuxième Spoke parce que… pourquoi pas ? Surtout parce qu’il nous permettra de tester les communications entre deux environnements séparés.

Le Hub devient le point commun pour les services réseau et la sécurité. Les Spokes gardent leurs propres règles et tables de routage.

```mermaid
flowchart TB
    PC["Poste personnel · IP masquée"]

    subgraph H["vnet-hub · 10.30.0.0/16"]
        Admin["vm-hub-admin · 10.30.4.4 · snet-management"]
        FW["fw-hub Basic · 10.30.1.4 · AzureFirewallSubnet"]
        M["AzureFirewallManagementSubnet · gestion du Firewall"]
        Reserved["GatewaySubnet et AzureBastionSubnet · réservés"]
    end

    subgraph S1["vnet-spoke1 · 10.40.0.0/16"]
        VM1["VM-spoke1 · 10.40.1.4 · snet-workload · NSG et rt-spoke1"]
    end

    subgraph S2["vnet-spoke2 · 10.50.0.0/16"]
        VM2["vm-spoke2 · 10.50.1.4 · snet-workload2 · NSG et rt-spoke2"]
    end

    PC -->|"SSH"| Admin
    Admin <-->|"Peering Hub–Spoke 1"| VM1
    Admin <-->|"Peering Hub–Spoke 2"| VM2
    VM1 -.->|"UDR vers le Spoke 2"| FW
    VM2 -.->|"UDR vers le Spoke 1"| FW
    FW --- M
```

![Le Hub utilise 10.30.0.0/16 et le DNS fourni par Azure.](../screenshots/03-azure-networking/hub-vnet.png)

## 2. On prépare le Hub et ses sous-réseaux

On crée `vnet-hub` avec l’espace d’adressage `10.30.0.0/16`, puis ses sous-réseaux.

| Sous-réseau | Préfixe | Rôle |
| --- | --- | --- |
| `default` | `10.30.0.0/24` | Sous-réseau initial du VNet |
| `AzureFirewallSubnet` | `10.30.1.0/26` | Hébergement du Firewall |
| `GatewaySubnet` | `10.30.2.0/24` | Réservation pour une passerelle |
| `AzureBastionSubnet` | `10.30.3.0/26` | Réservation pour Azure Bastion |
| `snet-management` | `10.30.4.0/24` | Hébergement de la VM d’administration |

Les noms `AzureFirewallSubnet`, `GatewaySubnet` et `AzureBastionSubnet` sont réservés aux services Azure correspondants.

À cette étape, on prépare les emplacements de la passerelle et de Bastion. Le Firewall et la VM d’administration seront les composants utilisés pour construire et tester cette architecture.

![Les sous-réseaux du Hub avant l’ajout du sous-réseau de management Firewall.](../screenshots/03-azure-networking/hub-subnets.png)

## 3. On ajoute les deux Spokes

On crée `vnet-spoke1` et `vnet-spoke2`. Chacun accueille un environnement de travail distinct.

| Réseau | Sous-réseau | Préfixe du sous-réseau |
| --- | --- | --- |
| `vnet-spoke1` | `snet-workload` | `10.40.1.0/24` |
| `vnet-spoke2` | `snet-workload2` | `10.50.1.0/24` |

Cette séparation permet d’appliquer des règles et des routes propres à chaque environnement. Une communication entre les deux Spokes devra suivre le chemin qu’on lui aura donné.

![Sous-réseau snet-workload du Spoke 1.](../screenshots/03-azure-networking/spoke1-subnet.png)

![Sous-réseau de travail du Spoke 2.](../screenshots/03-azure-networking/spoke2-subnet.png)

## 4. On déploie les VM

On installe une VM d’administration dans le Hub et une VM de travail dans chaque Spoke.

| Machine | Sous-réseau | Adresse IP privée |
| --- | --- | --- |
| `vm-hub-admin` | `snet-management` | `10.30.4.4` |
| `VM-spoke1` | `snet-workload` | `10.40.1.4` |
| `vm-spoke2` | `snet-workload2` | `10.50.1.4` |

Les VM des Spokes utilisent Ubuntu 24.04.

La VM du Hub sert de point d’administration. On s’y connecte en SSH depuis mon ordinateur, puis on l’utilise pour tester les communications avec les deux environnements.

## 5. On limite les entrées avec les NSG

On commence par l’accès d’administration. Dans le NSG de `vm-hub-admin`, on autorise mon adresse IP publique à se connecter sur TCP 22.

| Paramètre | Valeur |
| --- | --- |
| Nom de la règle | `SSH` |
| Priorité | `300` |
| Source | Mon adresse IP publique, masquée |
| Protocole | TCP |
| Port de destination | `22` |
| Action | Allow |

L’objectif est de limiter l’accès SSH à mon poste.

![Règle SSH avec l’adresse IP personnelle masquée.](../screenshots/03-azure-networking/ssh-source-masquee.png)

On configure ensuite les NSG des Spokes pour autoriser les connexions d’administration depuis `10.30.4.0/24`. Les règles ICMP permettront les tests de ping. Une règle Deny bloque les autres entrées.

Voici la configuration initiale utilisée pendant cette phase.

| NSG | Priorité | Trafic | Source | Destination | Action |
| --- | --- | --- | --- | --- | --- |
| `VM-spoke1-nsg` | 304 | TCP 22 | `10.30.4.0/24` | `10.40.0.0/16` | Allow |
| `VM-spoke1-nsg` | 305 | TCP 80 | `10.0.0.0/8` | `10.40.0.0/24` | Allow |
| `VM-spoke1-nsg` | 306 | ICMP | `10.0.0.0/8` | `10.40.0.0/16` | Allow |
| `VM-spoke1-nsg` | 351 | Tout | Tout | Tout | Deny |
| `vm-spoke2-nsg` | 301 | TCP 22 | `10.30.4.0/24` | `10.50.0.0/16` | Allow |
| `vm-spoke2-nsg` | 302 | TCP 80 | `10.0.0.0/8` | `10.50.0.0/24` | Allow |
| `vm-spoke2-nsg` | 303 | ICMP | `10.0.0.0/8` | `10.50.0.0/16` | Allow |
| `vm-spoke2-nsg` | 350 | Tout | Tout | Tout | Deny |

Azure examine les règles du plus petit numéro au plus grand. Dès qu’une règle correspond au paquet, elle décide de son traitement.

Les autorisations passent donc avant le refus général. Si on place le Deny avant les règles Allow, on obtient surtout un réseau très calme.

Les destinations des règles HTTP initiales sont à distinguer des sous-réseaux des VM. `10.40.0.0/24` ne contient pas `10.40.1.4`, et `10.50.0.0/24` ne contient pas `10.50.1.4`. Le nom d’une règle ne suffit donc pas à comprendre ce qu’elle autorise. Il faut lire ses adresses.

![Configuration initiale des règles entrantes du Spoke 1.](../screenshots/03-azure-networking/nsg-spoke1.png)

![Configuration initiale des règles entrantes du Spoke 2.](../screenshots/03-azure-networking/nsg-spoke2.png)

## 6. On relie le Hub aux Spokes

Maintenant qu’on a trois réseaux séparés, il serait peut-être temps de faire quelque chose.

On crée les peerings suivants.

- Hub ↔ Spoke 1.
- Hub ↔ Spoke 2.

Le peering permet aux réseaux liés de communiquer par leurs adresses privées, sur le réseau Azure.

Il est **non transitif**. Le Spoke 1 connaît le Hub, et le Hub connaît le Spoke 2. Cela ne donne pas automatiquement au Spoke 1 un chemin vers le Spoke 2.

On commence donc avec des liaisons Hub–Spoke. Le transit entre les Spokes sera construit avec le Firewall et les tables de routage.

Le paramètre de réception du trafic transféré intervient lorsqu’un paquet arrive par le Hub après avoir été relayé par le Firewall. Cette autorisation doit accompagner les routes et les règles de filtrage.

![Création initiale du peering hub-to-spoke2, avant la configuration du transit par le Firewall.](../screenshots/03-azure-networking/peering-initial.png)

## 7. On teste avant d’ajouter le Firewall

On vérifie les communications à cette étape de la construction.

| Test | Résultat |
| --- | --- |
| Spoke 1 vers Spoke 2 | 4 paquets envoyés, aucun reçu, 100 % de perte |
| SSH depuis mon ordinateur vers `vm-hub-admin` | Réussite |
| Hub vers `10.40.1.4` | 5 paquets envoyés, 5 reçus |
| Hub vers `10.50.1.4` | 4 paquets envoyés, 4 reçus |

Depuis le Spoke 1, on lance ce premier test.

```bash
ping -c 4 10.50.1.4
```

`ping` envoie des requêtes ICMP Echo. L’option `-c 4` limite le test à quatre requêtes. La destination est la VM du Spoke 2.

Résultat, **100 % de paquets perdus**. Pour une fois, c’est exactement ce qu’on voulait à cette étape.

Les peerings permettent au Hub de joindre les deux Spokes. Le transit inter-Spokes reste à mettre en place.

![Premier test entre les Spokes avec 100 % de perte.](../screenshots/03-azure-networking/ping-spokes-initial.png)

Depuis la VM du Hub, on teste ensuite chaque VM de travail.

```bash
ping 10.40.1.4
ping 10.50.1.4
```

Sans l’option `-c`, `ping` continue jusqu’à son interruption. On l’arrête avec `Ctrl+C`, puis on lit le bilan.

Les deux VM répondent. Le Hub communique bien avec chacun de ses Spokes.

PowerShell sert de terminal sur mon ordinateur. Une fois la session SSH ouverte, ces commandes s’exécutent sous Linux sur la VM distante.

![Les deux VM des Spokes répondent aux tests lancés depuis vm-hub-admin.](../screenshots/03-azure-networking/ping-hub-spokes.png)

## 8. On déploie Azure Firewall Basic

On va maintenant ajouter un Firewall, histoire de centraliser le trafic et d’attirer l’attention de notre abonnement Azure.

On déploie `fw-hub` dans `AzureFirewallSubnet`, avec la Firewall Policy `fw-policy`.

| Composant | Valeur |
| --- | --- |
| Firewall | `fw-hub` |
| Niveau | Basic |
| Adresse IP privée | `10.30.1.4` |
| Firewall Policy | `fw-policy` |
| IP publique de trafic | Ressource `pip-fw-hub` |
| IP publique de management | Ressource `pip-fw-management` |
| État du déploiement | Succeeded |

Azure Firewall Basic utilise une interface de management séparée. On ajoute donc le sous-réseau `AzureFirewallManagementSubnet`.

Cette interface porte les échanges de maintenance du service avec Microsoft. Les communications des VM passent par l’interface de trafic du Firewall.

Le NSG filtre les paquets aux sous-réseaux ou interfaces associés. Azure Firewall centralise le filtrage des flux routés vers lui. Il permet aussi de définir des règles applicatives par nom de domaine.

Azure Firewall Basic. Basic pour les fonctionnalités, un peu moins pour la facture.

![Azure Firewall Basic déployé avec ses interfaces de trafic et de management.](../screenshots/03-azure-networking/firewall-basic.png)

## 9. On autorise ICMP et SSH dans la Firewall Policy

Dans `fw-policy`, on crée la collection réseau `Allow-InterSpoke`, avec la priorité `100`, dans le groupe réseau de priorité `200`.

On autorise ICMP et SSH entre les deux sous-réseaux de travail.

| Source | Destination | Protocole | Port de destination | Action |
| --- | --- | --- | --- | --- |
| `10.40.1.0/24` | `10.50.1.0/24` | ICMP | `*` | Allow |
| `10.50.1.0/24` | `10.40.1.0/24` | ICMP | `*` | Allow |
| `10.40.1.0/24` | `10.50.1.0/24` | TCP | `22` | Allow |
| `10.50.1.0/24` | `10.40.1.0/24` | TCP | `22` | Allow |

La source désigne le réseau qui initie la communication. La destination désigne le réseau visé. Le protocole et le port précisent le trafic autorisé.

ICMP n’utilise pas de ports TCP ou UDP. Le champ `*` accompagne donc ici les règles de ping.

Les règles dans les deux sens permettent à chaque Spoke d’initier des échanges. Le suivi d’état prend en charge les réponses aux connexions autorisées.

![Règles réseau autorisant ICMP et TCP 22 entre les deux Spokes.](../screenshots/03-azure-networking/firewall-regles-reseau.png)

**Avoir un Firewall, c’est bien. Faire passer le trafic par celui-ci, c’est mieux.**

On vient de définir ce que le Firewall autorise. Il faut maintenant lui envoyer les paquets.

Les NSG restent également dans le trajet. Pour ces flux privés traités par les règles réseau, le Firewall conserve par défaut l’adresse IP source. Le NSG du Spoke de destination doit donc accepter la source du Spoke émetteur.

## 10. On donne une direction au trafic avec les UDR

On crée deux tables de routage, puis on les associe aux sous-réseaux de travail.

| Table | Sous-réseau associé | Destination | Type du prochain saut | Adresse du prochain saut |
| --- | --- | --- | --- | --- |
| `rt-spoke1` | `snet-workload` — `10.40.1.0/24` | `10.50.0.0/16` | Virtual Appliance | `10.30.1.4` |
| `rt-spoke2` | `snet-workload2` — `10.50.1.0/24` | `10.40.0.0/16` | Virtual Appliance | `10.30.1.4` |

Azure fournit les routes système, notamment celles liées aux peerings. Les UDR ajoutent les chemins personnalisés dont on a besoin.

Le préfixe indique les destinations concernées. Le prochain saut, ou **Next Hop**, indique à quel équipement remettre le paquet. Ici, on choisit le Firewall.

![Table rt-spoke1 associée à snet-workload et route vers le Spoke 2.](../screenshots/03-azure-networking/routes-spoke1.png)

![Table rt-spoke2 associée à snet-workload2 et route vers le Spoke 1.](../screenshots/03-azure-networking/routes-spoke2.png)

Azure sélectionne d’abord le préfixe correspondant le plus précis. À préfixe identique, la route personnalisée est prioritaire sur les routes BGP et système.

Cette règle explique pourquoi on conserve des routes spécifiques vers les Spokes, même avec une route par défaut vers le Firewall.

### Le paquet part vers l’autre Spoke

Pour joindre `10.50.1.4`, la VM du Spoke 1 utilise la route vers `10.50.0.0/16`. Le paquet rejoint le Firewall, qui applique ses règles, puis poursuit vers le Spoke 2.

Le retour utilise la route de `rt-spoke2` vers `10.40.0.0/16`. On garde ainsi le Firewall sur les deux sens du trajet.

```mermaid
sequenceDiagram
    participant A as VM-spoke1 · 10.40.1.4
    participant F as fw-hub · 10.30.1.4
    participant B as vm-spoke2 · 10.50.1.4

    A->>F: Aller · rt-spoke1 vers 10.50.0.0/16
    Note over A,F: NSG sortant et peering
    F->>B: Filtrage réseau puis peering et NSG entrant
    Note over F,B: Adresse source privée conservée par défaut
    B->>F: Retour · rt-spoke2 vers 10.40.0.0/16
    F->>A: Suivi d’état et retour vers le Spoke 1
```

Après configuration, les tests de **ping et de SSH entre les deux Spokes réussissent**.

### On dirige aussi les sorties Internet

On ajoute la route `route-to-internet` dans chacune des deux tables.

| Paramètre | Valeur |
| --- | --- |
| Préfixe de destination | `0.0.0.0/0` |
| Type du prochain saut | Virtual Appliance |
| Adresse du prochain saut | `10.30.1.4` |

`0.0.0.0/0` est la route par défaut. Elle s’applique lorsqu’aucune route plus précise ne correspond à la destination.

Les sorties Internet des sous-réseaux de travail passent ainsi par Azure Firewall.

![Route par défaut vers Azure Firewall.](../screenshots/03-azure-networking/route-internet.png)

## 11. On autorise Google et on regarde ce qui sort

On ajoute la collection applicative `Allow-HTTPs` dans `fw-policy`.

| Paramètre | Valeur |
| --- | --- |
| Priorité de la collection | `110` |
| Priorité du groupe applicatif | `300` |
| Sources | `10.40.1.0/24` et `10.50.1.0/24` |
| Protocole et port | HTTPS — `443` |
| FQDN autorisé | `www.google.com` |
| Action | Allow |

Les règles réseau utilisent les adresses, les protocoles et les ports. Les règles applicatives permettent ici de filtrer par **FQDN**, le nom complet du site.

Pour HTTPS, le Firewall utilise notamment le nom présenté pendant la négociation TLS.

Les règles réseau sont évaluées avant les règles applicatives. Une autorisation réseau trop large peut donc laisser passer un flux avant son évaluation par la restriction applicative.

![Règles applicatives autorisant Google en HTTPS depuis les deux Spokes.](../screenshots/03-azure-networking/firewall-regles-applicatives.png)

### Google répond, Wikipedia échoue

Depuis la session SSH de `vm-spoke2`, on lance les commandes suivantes.

```bash
curl -4 -I --connect-timeout 5 https://www.google.com
curl -4 -I --connect-timeout 5 https://www.wikipedia.org
```

| Élément | Utilité |
| --- | --- |
| `curl` | Envoie la requête HTTP(S) |
| `-4` | Force l’utilisation d’IPv4 |
| `-I` | Demande les en-têtes HTTP avec une requête HEAD |
| `--connect-timeout 5` | Limite la phase de connexion à cinq secondes |
| URL | Désigne le site ciblé en HTTPS, sur le port 443 |

Google répond avec `HTTP/2 200`.

Google fonctionne. Internet n’a donc pas entièrement disparu.

Pour Wikipedia, la commande renvoie l’erreur suivante.

```text
curl: (35) OpenSSL SSL_connect: SSL_ERROR_SYSCALL in connection to www.wikipedia.org:443
```

Le résultat du test est un échec pendant la connexion TLS. On retient donc deux résultats distincts.

| Destination | Résultat |
| --- | --- |
| `www.google.com` | Réponse HTTP 200 |
| `www.wikipedia.org` | Échec de connexion TLS, erreur curl 35 |

![Google répond 200 et le test vers Wikipedia échoue pendant la connexion TLS.](../screenshots/03-azure-networking/tests-https.png)

### On suit le trajet aller-retour vers Internet

```mermaid
sequenceDiagram
    participant V as vm-spoke2 · 10.50.1.4
    participant F as fw-hub · 10.30.1.4
    participant W as Site Internet · www.google.com

    V->>F: UDR 0.0.0.0/0 vers le Firewall
    Note over V,F: NSG et peering
    F->>W: Contrôle du FQDN et sortie publique
    W->>F: Réponse sur la connexion publique
    F->>V: Retour associé à la session privée
```

Pour les règles applicatives, le Firewall agit comme proxy et applique la traduction de source. Le site distant voit l’adresse de sortie publique du Firewall.

C’est le rôle du **SNAT**, ou Source Network Address Translation. Il permet de présenter une adresse de sortie publique aux services Internet.

### On vérifie l’adresse de sortie

On exécute ensuite ce test.

```bash
curl -4 --connect-timeout 5 https://api.ipify.org
```

`curl` interroge un service qui renvoie l’adresse IP publique de son client.

- `-4` force IPv4.
- `--connect-timeout 5` limite la phase de connexion à cinq secondes.
- Sans `-I`, on récupère le corps de la réponse, ici l’adresse IP.

On compare le résultat à l’adresse publique du Firewall. **Les deux adresses correspondent.**

On relie ainsi la sortie observée depuis la VM à celle du Firewall. L’adresse publique personnelle utilisée pour administrer le Hub reste masquée.

## 12. Ce qu’on garde pour la suite

Ce projet m’a permis de travailler la segmentation, les peerings, les NSG, Azure Firewall et les UDR sur une même architecture.

Le point qui compte le plus est le trajet complet du paquet. On regarde sa source, sa destination, la route choisie et les règles rencontrées. On fait le même travail pour le retour.

Le passage d’un trafic privé entre Spokes à une sortie Internet m’a aussi permis de distinguer le routage, le filtrage et la traduction d’adresses.

Pour le dépannage, je garde les configurations et les résultats des tests ensemble. Un ping qui échoue, un SSH refusé et une erreur TLS orientent vers des vérifications différentes. Modifier trois composants au hasard reste une méthode assez efficace pour créer un quatrième problème.

### Références techniques

- [Déploiement d’Azure Firewall Basic et de sa policy](https://learn.microsoft.com/en-us/azure/firewall/deploy-firewall-basic-portal-policy)
- [Routage et sélection des routes Azure](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Paramètres des peerings](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering)
- [Évaluation des règles NSG](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [SNAT et plages privées](https://learn.microsoft.com/en-us/azure/firewall/snat-private-range)

[Accueil du portfolio](../README.md)
