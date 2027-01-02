![[hannibal.gif]]
# Rappel IPv4
## Role Couche Reseau
- **addressage logique:** tmed ou testa3mel des adresse IP
- **Routage:** tel9a tri9 lel destination
- **forwarding**
- **Connexion mabin les reseaux**
- **Gestion de la taille des paquets**
- **Signalisation d'erreur**
## Format Entete IPv4
![[IP_HEADER_FORMAT.png]]

> [!info] En-tête IPv4
> | Champ | Taille | Rôle |
> | :--- | :--- | :--- |
> | **Version** | 4 bits | Indique la version IP : 4 pour IPv4 |
> | **IHL** | 4 bits | Longueur de l'en-tête |
> | **DSCP / ECN** | 8 bits | Gestion de la priorité et signalisation de congestion |
> | **Total Length** | 16 bits | Taille totale du paquet : en-tête + données |
> | **Identification** | 16 bits | Identifie les fragments d'un même paquet |
> | **Flags** | 3 bits | Contrôle notamment la fragmentation |
> | **Fragment Offset** | 13 bits | Position d'un fragment dans le paquet original |
> | **TTL** | 8 bits | Limite le nombre de routeurs traversés |
> | **Protocol** | 8 bits | Identifie le protocole transporté : TCP, UDP, ICMP... |
> | **Header Checksum** | 16 bits | Vérifie l'intégrité de l'en-tête |
> | **Source Address** | 32 bits | Adresse IPv4 de la source |
> | **Destination Address** | 32 bits | Adresse IPv4 de destination |
> | **Options** | variable | Informations supplémentaires, rarement utilisées |
## Fragmentation
- Ida MTU 9lila le routeur y9asam le paquet en fragments bech yerselhom (ghir f IPv4) jaya couteuse 3la routeur
## MTU
- Kol reseau de niveau 2 3andah MTU ta3ah
- MTU hiya la taille maximal ta3 PDU
## Champ Paquet Fragmenté
 
 >[!info] En-tête IPv4
> | Champ |  Rôle |
> | :--- | :--- |
> | **ID** | ID ta3 le paquet |
> | **Place du Fragment** | position ta3 le fragment fel paquet|
> | **DF** | ida 1 ma3netha don't fragment |
> | **MF** | ida 0 ma3netha no more fragment |
## Adressage
- Adresse fiha 4 octet
- ta7taj l'adresse + masque sous-reseau
- l'adresse mkewna men partie reseau + partie hote
- meme partie reseau = mem reseau
- masque ykhalik tfera9 partie reseau men partie hote
> [!info] IPv4 Address Classes
> | Class | Prefix | netid | Remaining Field |
> | :--- | :--- | :--- | :--- |
> | **Class A** | `0` | 7 bits | hostid |
> | **Class B** | `10` | 14 bits | hostid |
> | **Class C** | `110` | 21 bits | hostid |
> | **Class D** | `1110` | — | Multicast group ID (28 bits) |
> | **Class E** | `1111` | — | (reserved for future use) (28 bits) |

> [!info] Adresses IP spéciales
> | Format / Adresse | Nom | Rôle / Description |
> | :--- | :--- | :--- |
> | `<net-id><0>` | Adresse réseau | Ne peut être attribuée à aucun des ordinateurs du réseau. |
> | `<0><host-id>` | Adresse machine | Représente la machine spécifiée par le host-ID sur le réseau courant. |
> | `<net-id><1>` | Adresse de diffusion (*broadcast*) | Permet d'envoyer à toutes les machines situées sur le réseau spécifié par le net-id. |
> | `<net-id>=1` et `<host-id>=0` | Masque du réseau | Obtention du masque du réseau. |
> | `<0><0>` | Route par défaut | Utilisée dans les routeurs comme route par défaut. |
> | `127.0.0.1` | Machine locale (*localhost*) | Désigne la machine locale. |

> [!info] Adresses IP privées
> | Classe | Début de la plage | Fin de la plage | Nombre de réseaux |
> | :--- | :--- | :--- | :--- |
> | **A** | `10.0.0.0` | — | 1 |
> | **B** | `172.16.0.0` | `172.31.0.0` | 16 |
> | **C** | `192.168.0.0` | `192.168.255.0` | 256 |
## NAT
- Network Address Translation ytarjam adresse prive el public
## Subnetting
- T9assam reseau kbir el plusieurs sous-réseaux
- Tna9Ass nombre d'entrées fel la table de routage
- tna9as la surcharge réseau
- **Classless Subnetting:** tselef des bits men la parties hots bech dir des sous reseau
- **Magic number:** valeur positionnelle du dernier bit a 1
![[Subenet_Magic_Number.png]]
# Routage
## Routeur
- Ydir le lien mabin les réseaux
- Yel9a best path lel destination
- 3ando table de routage
## Default Gateway
- adresse ta3 l'équipement li yerselah pc ki ysiyi yersel el un autre reseau (en gros adresse ta3 routeur)
## Routage Statique
- Tektob les routes bel yed ki el macon
### Pros
- Alaa (Simple)
- Securisé
### Cons
- S3ib fel administration
- Ida tetbedel 3afsa fel Reseau ba7
## Routage Dynamique
- Les routes yendaro automatiquement
### Pros
- mli7 f reseau kbir
- Ida tetbedel 3afsa fel Reseau mchi ba7
### Cons
- Mchi Alaa
- Yconsomi bzaf
> [!info] Comparaison : Routage statique vs Routage dynamique
> | Critère | Routage statique | Routage dynamique |
> | :--- | :--- | :--- |
> | **Configuration** | Manuelle | Automatique après configuration du protocole |
> | **Adaptation aux pannes** | Manuelle, sauf route de secours | Automatique selon le protocole |
> | **Ressources** | Faibles | Plus importantes |
> | **Complexité** | Faible | Plus élevée |
> | **Utilisation** | Petits réseaux | Réseaux moyens et grands |
## Autonmous Systems (AS)
- Les routeurs yetlemo en groupes assemhom AS yesta3mlo protocole IP ou gere par organisation wa7da
- les AS yesta3mlo meme protocole de routage
- Kol AS 3andah numero ASN
- IANA tweza3 had ASN 3la des registres regionaux ou homa ywez3o ASN 3la el peasants
### Routage Intra-AS et Routage Inter-AS
- Nafs AS = RIP,OSPF
- mchi Nafs AS = BGP
## Distance Administrative
- Numero ykhali routeur Cisco yjugi ida ma3loma fiable wela la
- kol ma 9lil kol ma khir
> [!info] Valeurs de distance administrative par défaut (Cisco)
> | Source de la route | Distance administrative |
> | :--- | :--- |
> | Réseau directement connecté | 0 |
> | Route statique | 1 |
> | EIGRP interne | 90 |
> | OSPF | 110 |
> | RIP | 120 |
> | EIGRP externe | 170 |
> | Route inconnue | 255 |


# Chabiba 3jezt nkemel Ida Kayen Li Baghi ykemel this bs mar7ba sinon rani 7abes f page 43

# Fichiers Utiles
 - [[RAV1_ROUTAGE_RSID.pdf|Cours]]