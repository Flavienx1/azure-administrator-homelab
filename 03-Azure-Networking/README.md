# Module 3 · Trois réseaux, un Hub et un Firewall

**État · Architecture déployée et tests de connectivité confirmés.**

On part sur un Hub et deux Spokes dans `rg-Hubspoke`, en France Central. Le but est de séparer les environnements et de centraliser le filtrage. Les essais ci-dessous montrent la construction du réseau et les états successifs observés. Les points encore à confirmer figurent à la fin.

## 1. On sépare les réseaux

Le Hub accueillera l’administration et le Firewall. Chaque Spoke aura sa VM et son sous-réseau de travail. On va ajouter un deuxième Spoke parce que… pourquoi pas ? Surtout parce qu’il nous permettra de tester un flux entre deux environnements séparés.

Le Hub devient le point commun. On pourra y centraliser les services réseau et les règles de sécurité. Le schéma représente les ressources et les liaisons documentées. Les contrôles encore manquants restent indiqués dans le récit.

```mermaid
flowchart TB
    PC["Poste personnel · IP masquée"]
    subgraph H["vnet-hub · 10.30.0.0/16"]
        Admin["vm-hub-admin · 10.30.4.4 · snet-management · 10.30.4.0/24"]
        FW["fw-hub Basic · 10.30.1.4 · AzureFirewallSubnet"]
        M["AzureFirewallManagementSubnet · gestion du Firewall"]
        Reserved["GatewaySubnet et AzureBastionSubnet · réservés dans ce récit"]
    end
    subgraph S1["vnet-spoke1 · 10.40.0.0/16"]
        VM1["VM-spoke1 · 10.40.1.4 · snet-workload · NSG et rt-spoke1"]
    end
    subgraph S2["vnet-spoke2 · 10.50.0.0/16"]
        VM2["vm-spoke2 · 10.50.1.4 · snet-workload2 · NSG et rt-spoke2"]
    end
    PC -->|"SSH vers le Hub · réussite rapportée"| Admin
    Admin <-->|"Peering Hub–Spoke 1"| VM1
    Admin <-->|"Peering Hub–Spoke 2"| VM2
    VM1 -.->|"UDR vers le Spoke 2"| FW
    VM2 -.->|"UDR vers le Spoke 1"| FW
    FW --- M
```

Le préfixe du Hub est visible sur sa vue d’ensemble. Pour les Spokes, les préfixes /16 sont ceux utilisés dans les règles et les routes fournies. Les captures des sous-réseaux confirment les /24 de travail.

![Le Hub utilise 10.30.0.0/16 et le DNS fourni par Azure.](../screenshots/03-azure-networking/hub-vnet.png)

*Le Hub utilise 10.30.0.0/16 et le DNS fourni par Azure.*

## 2. On prépare le Hub et ses sous-réseaux

On crée `vnet-hub`, puis les sous-réseaux nécessaires. Certains noms sont imposés par les services Azure auxquels ils sont destinés.

| Sous-réseau | Préfixe observé | Rôle dans le projet |
| --- | --- | --- |
| `default` | `10.30.0.0/24` | Présent dans la capture, usage non documenté |
| `AzureFirewallSubnet` | `10.30.1.0/26` | Héberge le Firewall |
| `GatewaySubnet` | `10.30.2.0/24` | Réservé à une passerelle, aucun déploiement de passerelle documenté ici |
| `AzureBastionSubnet` | `10.30.3.0/26` | Réservé à Bastion, son déploiement n’est pas couvert ici |
| `snet-management` | `10.30.4.0/24` | Héberge la VM d’administration |

Créer le sous-réseau réserve la place. Le service correspondant doit encore être déployé. On ajoutera le sous-réseau de gestion du Firewall au moment du déploiement Basic.

![Les cinq sous-réseaux du Hub avant l’ajout du sous-réseau de management Firewall.](../screenshots/03-azure-networking/hub-subnets.png)

*Les cinq sous-réseaux du Hub avant l’ajout du sous-réseau de management Firewall.*

## 3. On ajoute les deux Spokes

On crée `vnet-spoke1` et `vnet-spoke2`. Chacun accueille son environnement de travail. Cette séparation permet d’appliquer des routes et des règles différentes.

| Réseau | Sous-réseau réellement affiché | Préfixe |
| --- | --- | --- |
| `vnet-spoke1` | `snet-workload` | `10.40.1.0/24` |
| `vnet-spoke2` | `snet-workload2` | `10.50.1.0/24` |

On garde les noms du portail, même si les étapes préparatoires les appelaient « workload1 » et « workload2 ».

![Le Spoke 1 contient snet-workload en 10.40.1.0/24.](../screenshots/03-azure-networking/spoke1-subnet.png)

*Le Spoke 1 contient snet-workload en 10.40.1.0/24.*

![Le Spoke 2 contient son sous-réseau de travail en 10.50.1.0/24.](../screenshots/03-azure-networking/spoke2-subnet.png)

*Le Spoke 2 contient son sous-réseau de travail en 10.50.1.0/24.*

## 4. On déploie les VM

On place `vm-hub-admin` dans `snet-management`, `VM-spoke1` dans `snet-workload` et `vm-spoke2` dans `snet-workload2`. La VM du Hub servira de point d’administration et de départ pour les tests.

Les tests ciblent `10.40.1.4` pour le Spoke 1 et `10.50.1.4` pour le Spoke 2. Les vues des VM fournies indiquent Ubuntu 24.04. L’adresse privée de la VM du Hub est `10.30.4.4`, confirmée après relecture du lab.

## 5. On limite les entrées avec les NSG

On autorise l’adresse publique de mon poste vers TCP 22 pour l’accès SSH d’administration. La capture montre une règle `SSH`, priorité `300`, avec l’action `Allow`. Son cadrage ne montre pas le nom du NSG. La relecture du lab confirme qu’elle appartient au NSG de `vm-hub-admin`. La liste du portail affiche `vm-hub-admin-nsg`.

![La règle SSH autorise TCP 22 depuis l’adresse personnelle, masquée avant publication.](../screenshots/03-azure-networking/ssh-source-masquee.png)

*La règle SSH autorise TCP 22 depuis l’adresse personnelle, masquée avant publication.*

Pour les Spokes, on autorise le SSH depuis `10.30.4.0/24`. On ajoute ensuite une règle de refus des autres entrées. Les captures montrent aussi des règles HTTP et ICMP plus larges.

| NSG | Priorité | Trafic | Source | Destination | Action |
| --- | --- | --- | --- | --- | --- |
| `VM-spoke1-nsg` | 304 | TCP 22 | `10.30.4.0/24` | `10.40.0.0/16` | Allow |
| `VM-spoke1-nsg` | 305 | TCP 80 | `10.0.0.0/8` | `10.40.0.0/24` sur cette capture | Allow |
| `VM-spoke1-nsg` | 306 | ICMP | `10.0.0.0/8` | `10.40.0.0/16` | Allow |
| `VM-spoke1-nsg` | 351 | Tout | Tout | Tout | Deny |
| `vm-spoke2-nsg` | 301 | TCP 22 | `10.30.4.0/24` | `10.50.0.0/16` | Allow |
| `vm-spoke2-nsg` | 302 | TCP 80 | `10.0.0.0/8` | `10.50.0.0/24` | Allow |
| `vm-spoke2-nsg` | 303 | ICMP | `10.0.0.0/8` | `10.50.0.0/16` | Allow |
| `vm-spoke2-nsg` | 350 | Tout | Tout | Tout | Deny |

Azure examine les règles du plus petit numéro au plus grand. La première correspondance décide. Les autorisations ciblées passent donc avant le refus général. On garde le contrôle sur ce qui entre dans les VM.

On remarque deux limites dans cet état. Les destinations HTTP /24 affichées ne contiennent pas les VM en `10.40.1.4` et `10.50.1.4`. Une autre capture du Spoke 1 montre ensuite `10.40.0.0/16`. De plus, les règles SSH visibles autorisent le Hub uniquement. Une autorisation dans le Firewall ne suffira pas à ouvrir un SSH provenant de l’autre Spoke.

![État des règles entrantes du Spoke 1, avec les autorisations avant le Deny.](../screenshots/03-azure-networking/nsg-spoke1.png)

*État des règles entrantes du Spoke 1, avec les autorisations avant le Deny.*

![État des règles entrantes du Spoke 2.](../screenshots/03-azure-networking/nsg-spoke2.png)

*État des règles entrantes du Spoke 2.*

## 6. On relie le Hub aux Spokes

On crée les peerings `Hub ↔ Spoke 1` et `Hub ↔ Spoke 2`. Le peering permet des échanges privés entre les réseaux liés. Il est non transitif. Relier chacun des Spokes au Hub ne crée pas une liaison directe entre eux.

Pour transporter ensuite un paquet transféré par le Firewall, le peering doit autoriser la réception du trafic transféré dans le sens concerné. Les routes et le Firewall doivent également être configurés. La capture de création initiale montre cette option décochée côté Spoke 2. Les échanges retrouvés signalent son activation ultérieure, mais une vue finale des deux peerings reste à joindre.

![Écran initial du peering hub-to-spoke2, avant confirmation des paramètres finaux de transit.](../screenshots/03-azure-networking/peering-initial.png)

*Écran initial du peering hub-to-spoke2, avant confirmation des paramètres finaux de transit.*

## 7. On teste avant d’ajouter le Firewall

Maintenant qu’on a trois réseaux, on vérifie ce qui communique réellement.

| Test | Résultat observé |
| --- | --- |
| Spoke 1 vers Spoke 2 | 4 paquets envoyés, aucun reçu, 100 % de perte |
| SSH depuis mon ordinateur vers `vm-hub-admin` | Réussite rapportée |
| Hub vers `10.40.1.4` | 5 envoyés, 5 reçus, 0 % de perte |
| Hub vers `10.50.1.4` | 4 envoyés, 4 reçus, 0 % de perte |

100 % de paquets perdus entre les Spokes. Pour une fois, c’est le résultat attendu à cette étape. Les peerings donnent au Hub un accès à chaque Spoke. Aucun chemin de transit inter-Spokes n’a encore été validé.

Depuis le Spoke 1, la commande capturée est la suivante.

```bash
ping -c 4 10.50.1.4
```

`ping` envoie des requêtes ICMP Echo. `-c 4` limite le test à quatre requêtes. L’adresse est celle de la VM du Spoke 2. La perte confirme l’échec du test, sans identifier à elle seule le composant responsable.

Depuis le Hub, on a exécuté les deux commandes suivantes dans la session SSH.

```bash
ping 10.40.1.4
ping 10.50.1.4
```

Sans `-c`, le test continue jusqu’à son arrêt. Les captures montrent un arrêt par `Ctrl+C`, puis le bilan des réponses. PowerShell sert de terminal sur mon ordinateur. Ces commandes s’exécutent sous Linux dans les sessions SSH.

![Le premier ping inter-Spokes termine avec 100 % de perte.](../screenshots/03-azure-networking/ping-spokes-initial.png)

*Le premier ping inter-Spokes termine avec 100 % de perte.*

![Depuis vm-hub-admin, les deux VM de travail répondent au ping.](../screenshots/03-azure-networking/ping-hub-spokes.png)

*Depuis vm-hub-admin, les deux VM de travail répondent au ping.*

## 8. On déploie Azure Firewall Basic

On ajoute `fw-hub` dans `AzureFirewallSubnet`, avec la policy `fw-policy`. Sa référence SKU est **Basic**, son état de déploiement est **Succeeded** et son IP privée est `10.30.1.4`.

Basic impose une interface de management séparée. On ajoute donc `AzureFirewallManagementSubnet`. Le Firewall utilise `pip-fw-hub` pour le trafic et `pip-fw-management` pour sa gestion. Le préfixe du nouveau sous-réseau n’est pas visible dans les éléments fournis.

Le NSG filtre les paquets aux sous-réseaux ou interfaces associés. Azure Firewall centralise le filtrage des flux routés vers lui et permet aussi des règles applicatives par nom de domaine. Les deux contrôles se complètent.

Le sous-réseau de management porte les échanges de maintenance du service avec Microsoft. Les flux des VM traversent le Firewall côté trafic. On évite ainsi de mélanger gestion du service et trafic des applications.

Azure Firewall Basic. Basic pour les fonctionnalités, un peu moins pour l’attention à porter à la facture.

![fw-hub est déployé en Basic avec deux interfaces et l’adresse privée 10.30.1.4.](../screenshots/03-azure-networking/firewall-basic.png)

*fw-hub est déployé en Basic avec deux interfaces et l’adresse privée 10.30.1.4.*

## 9. On autorise ICMP et SSH dans la Firewall Policy

Dans `fw-policy`, on crée la collection réseau `Allow-InterSpoke`, priorité `100`, dans le groupe réseau de priorité `200`.

| Source | Destination | Protocole | Port destination | Action |
| --- | --- | --- | --- | --- |
| `10.40.1.0/24` | `10.50.1.0/24` | ICMP | `*` | Allow |
| `10.50.1.0/24` | `10.40.1.0/24` | ICMP | `*` | Allow |
| `10.40.1.0/24` | `10.50.1.0/24` | TCP | 22 | Allow |
| `10.50.1.0/24` | `10.40.1.0/24` | TCP | 22 | Allow |

La source désigne le réseau qui initie la connexion. La destination est le réseau visé. Le protocole et le port précisent le trafic autorisé. ICMP n’utilise pas de ports TCP ou UDP.

Les règles dans les deux sens permettent à chaque Spoke d’initier des échanges. Pour une connexion autorisée, le suivi d’état permet le retour.

Avoir un Firewall, c’est bien. Faire passer le trafic par celui-ci, c’est mieux. Ces règles accordent une autorisation au Firewall. Les UDR de l’étape suivante définissent le chemin.

Pour le SSH inter-Spokes, les NSG visibles restent un obstacle potentiel. Avec les règles réseau et les adresses privées de ce lab, le Firewall conserve normalement l’IP source privée. Une règle NSG qui attend une source dans le Hub ne correspond donc pas au paquet provenant de l’autre Spoke. La relecture du lab confirme ensuite la réussite du ping et du SSH entre les deux Spokes. Les captures NSG décrivent donc un état intermédiaire. Les règles finales qui ont permis le SSH restent à joindre pour rendre la configuration entièrement reproductible.

![Quatre règles réseau autorisent ICMP et TCP 22 entre les deux sous-réseaux de travail.](../screenshots/03-azure-networking/firewall-regles-reseau.png)

*Quatre règles réseau autorisent ICMP et TCP 22 entre les deux sous-réseaux de travail.*

## 10. On donne une direction au trafic avec les UDR

On crée `rt-spoke1` et `rt-spoke2`, puis on les associe aux sous-réseaux de travail. Les captures montrent les routes suivantes.

| Table | Sous-réseau associé | Destination | Next Hop |
| --- | --- | --- | --- |
| `rt-spoke1` | `snet-workload · 10.40.1.0/24` | `10.50.0.0/16` | Virtual Appliance · `10.30.1.4` |
| `rt-spoke2` | `snet-workload2 · 10.50.1.0/24` | `10.40.0.0/16` | Virtual Appliance · `10.30.1.4` |

Azure fournit les routes système, notamment celles liées aux peerings. Une UDR est une route personnalisée. Son préfixe indique les destinations concernées. Son prochain saut indique où remettre le paquet, ici au Firewall.

Azure choisit d’abord le préfixe correspondant le plus précis. À préfixe identique, la route personnalisée est prioritaire sur les routes BGP et système. Une route par défaut ne remplace donc pas toutes les routes plus spécifiques.

![rt-spoke1 envoie le préfixe du Spoke 2 vers le Firewall et est associée au sous-réseau de travail.](../screenshots/03-azure-networking/routes-spoke1.png)

*rt-spoke1 envoie le préfixe du Spoke 2 vers le Firewall et est associée au sous-réseau de travail.*

![rt-spoke2 fournit le chemin inverse vers le Spoke 1.](../screenshots/03-azure-networking/routes-spoke2.png)

*rt-spoke2 fournit le chemin inverse vers le Spoke 1.*

### Aller-retour entre les Spokes

Le schéma montre le chemin défini par les routes et les contrôles à franchir. Après configuration, le ping et le SSH entre les deux Spokes ont été confirmés réussis. Les sorties finales de ces commandes restent à joindre.

```mermaid
sequenceDiagram
    participant A as VM-spoke1 · 10.40.1.4
    participant F as fw-hub · 10.30.1.4
    participant B as vm-spoke2 · 10.50.1.4
    A->>F: Aller · rt-spoke1 vers 10.50.0.0/16
    Note over A,F: NSG sortant et peering
    F->>B: Règle réseau puis peering et NSG entrant
    Note over F,B: Source privée conservée par défaut
    B->>F: Retour · rt-spoke2 vers 10.40.0.0/16
    F->>A: État du flux et retour vers le Spoke 1
```

### Sortie Internet

On ajoute aussi une route `route-to-internet`.

| Paramètre | Valeur |
| --- | --- |
| Destination | `0.0.0.0/0` |
| Type du prochain saut | Virtual Appliance |
| Adresse du prochain saut | `10.30.1.4` |

Cette route couvre les destinations sans correspondance plus précise. Elle permet de diriger les sorties Internet vers le Firewall. La capture confirme ses valeurs. La relecture du lab confirme la présence de cette route dans `rt-spoke1` et `rt-spoke2`, associées aux sous-réseaux de travail.

![Route par défaut vers 10.30.1.4, avec le type VirtualAppliance.](../screenshots/03-azure-networking/route-internet.png)

*Route par défaut vers 10.30.1.4, avec le type VirtualAppliance.*

## 11. On autorise Google et on regarde ce qui sort

On ajoute dans `fw-policy` la collection applicative `Allow-HTTPs`, priorité `110`, dans le groupe applicatif de priorité `300`. Deux entrées autorisent `www.google.com` en HTTPS 443 depuis `10.40.1.0/24` et `10.50.1.0/24`.

La règle réseau utilise des adresses, des protocoles et des ports. La règle applicative permet ici de cibler un FQDN, le nom complet du site. Pour HTTPS, le Firewall peut utiliser le nom présenté dans la négociation TLS. Les règles réseau sont évaluées avant les règles applicatives. Une autorisation réseau trop large pourrait donc court-circuiter la restriction par domaine.

![Google est autorisé en HTTPS depuis les deux sous-réseaux de travail.](../screenshots/03-azure-networking/firewall-regles-applicatives.png)

*Google est autorisé en HTTPS depuis les deux sous-réseaux de travail.*

Depuis `vm-spoke2`, dans la session SSH, on lance les commandes capturées.

```bash
curl -4 -I --connect-timeout 5 https://www.google.com
curl -4 -I --connect-timeout 5 https://www.wikipedia.org
```

| Élément | Rôle dans le test |
| --- | --- |
| `curl` | Effectue la requête HTTP(S) |
| `-4` | Utilise IPv4 |
| `-I` | Demande les en-têtes HTTP avec une requête HEAD |
| `--connect-timeout 5` | Limite à cinq secondes la phase de connexion |
| URL | Désigne le site ciblé en HTTPS, port 443 |

Google répond `HTTP/2 200`. Internet n’a donc pas entièrement disparu. Pour Wikipedia, on observe `curl: (35)` et `SSL_ERROR_SYSCALL`. La connexion TLS échoue. Ce résultat est compatible avec le filtrage attendu, mais le journal Firewall correspondant reste nécessaire pour attribuer précisément le refus au Firewall.

![Google répond 200, puis la connexion TLS vers Wikipedia échoue. Les en-têtes contenant des cookies ont été masqués.](../screenshots/03-azure-networking/tests-https.png)

*Google répond 200, puis la connexion TLS vers Wikipedia échoue. Les en-têtes contenant des cookies ont été masqués.*

### Chemin Internet et traduction de source

```mermaid
sequenceDiagram
    participant V as vm-spoke2 · 10.50.1.4
    participant F as fw-hub · 10.30.1.4
    participant W as Site Internet · www.google.com
    V->>F: Sortie prévue par UDR 0.0.0.0/0
    Note over V,F: NSG et peering autorisent le trajet
    F->>W: Contrôle FQDN et sortie publique du Firewall
    W->>F: Réponse vers la connexion publique
    F->>V: Retour associé à la session privée
```

Avec les règles applicatives, le Firewall agit comme proxy et applique la traduction de source. Le site distant voit l’adresse de sortie publique du Firewall. Cette adresse est distincte de l’adresse publique personnelle masquée dans la règle SSH.

On a également exécuté ce test de sortie.

```bash
curl -4 --connect-timeout 5 https://api.ipify.org
```

`curl` demande au service l’adresse IP publique qu’il observe. `-4` force IPv4 et `--connect-timeout 5` limite la phase de connexion à cinq secondes. Sans `-I`, on récupère le corps de la réponse, ici l’adresse de sortie.

La comparaison effectuée dans le lab confirme que l’adresse renvoyée correspond à l’IP publique du Firewall. Ce résultat relie la sortie observée au Firewall. La valeur numérique, la capture de comparaison et la règle autorisant précisément `api.ipify.org` restent à joindre. Les entrées Google affichées plus haut ne suffisent pas à autoriser ce second FQDN.

## 12. Ce qu’on garde pour la suite

Ce lab m’a fait travailler la segmentation, les peerings, les NSG, Firewall Policy et les routes personnalisées sur le même trajet. Une autorisation ne crée pas une route. Une route ne crée pas une autorisation. On doit suivre le paquet à l’aller et au retour.

Les premiers pings donnent un point de comparaison. Les captures de règles permettent ensuite de confronter ce qu’on voulait autoriser à ce qu’on a réellement configuré. Le cas du SSH montre pourquoi on doit regarder l’adresse source vue par le NSG, même après un passage par le Firewall.

Pour administrer ce réseau, je garde les routes, les règles et les résultats des tests ensemble. C’est ce qui permet de chercher une cause de panne sans modifier trois composants au hasard.

### Vérifications encore nécessaires avant validation complète

- Joindre l’état final des peerings avec le trafic transféré autorisé.
- Joindre les règles NSG finales pour SSH inter-Spokes et les sorties finales des tests ping/SSH, dont la réussite a été confirmée.
- Compléter la preuve visuelle des deux routes par défaut, dont la présence sur chaque table a été confirmée.
- Joindre la capture du test d’IP de sortie et de la comparaison avec `pip-fw-hub`, la règle du FQDN de test et les éventuels journaux de refus.

### Références techniques utilisées pour vérifier le trajet

- [Déploiement de Firewall Basic et de sa policy](https://learn.microsoft.com/en-us/azure/firewall/deploy-firewall-basic-portal-policy)
- [Routage et sélection des routes Azure](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Paramètres des peerings](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering)
- [Évaluation des règles NSG](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [SNAT et plages privées](https://learn.microsoft.com/en-us/azure/firewall/snat-private-range)

[Accueil du portfolio](../README.md)
