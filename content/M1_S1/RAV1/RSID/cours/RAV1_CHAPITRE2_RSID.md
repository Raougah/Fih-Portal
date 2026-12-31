# Generalité 
## Couche Transport Fonctionnement
- Layer 3 ta3 fel model TCP/IP ou layer 4 fel model OSI
- Mdayra bech systeme ya3ref el ama application ymed les données reçu
- la couche transport dir la segmention win t9asam les données li trecevihom men couche application
- Hadok les segment  tzidelhom des information de controles kima le port ou numero de sequence
- F reassemblage testa3mel numero de sequence bech tressembli les segments ou terselhom lel couche application
## Multiplexage
- Couche transport tlem bzaf les données ta3 des application differentes ou terselhom fi ra7ba
![[RAV1_RSID_Multiplexage.png]]
##  Démultiplexage
- 3amaliya 3aksiya win ki trecevi ma3loma terselha lel application nichan
## Numéros de port
- Hada el ID li testa3mlo couche transport
- Codé sur 16 bits
- kayen 3 anwa3

> [!info] Port Number Ranges
> | Port Number Range | Port Group |
> | :--- | :--- |
> | 0 to 1023 | Well-known Ports |
> | 1024 to 49151 | Registered Ports |
> | 49152 to 65535 | Private and/or Dynamic Ports |

# TCP
## Ma3lomat 3la TCP
- Protocol ta3 la couche transport
- **Orienté connexion**
- **Fiable**: y3awed yersel les paquet perdu
- **Sequencing**:  yratab les paquets
- **Detection d'erreur**
- **Controle de flux:** y2adapti le debit ta3o 3la 7sab recepteur
- **Controle de coongestion:** y2adapti le debit ta3 3la 7sab reseau
- **Full-duplex:** tersel ou trecevi men zouj jihat
## Structure TCP
- Separé en deux parties **Header** et **Data**
![[TCP_HEADER_FORMAT.png]]

- **Sequence number:** numero de depart des octets, ykhalik tratab les segments, tchouf les données na9sin, **ISN** (initian Sequuence Nulber) ygolek min tebda tnumeroti les octets ki tsra la connexion m3a lowl
- **Acknowledgment Number:** numero ta3 le prochain octet li y9ar3o le recepteur,ykhalik ta3ref ch7al men données recevit, yconfirmi la reception ta3 les données lu 9bel
- **TCP Control Flags:** SYN,ACK,FIN,RST,PSH,URG, kol flag 3ando 1 bit f control bits kol wa7ed role ta3o ro7o takhraw gang 🥀
- **Window:** ygolek ch7al y9ad yrecevi recepteur, ou ch7al espace kayen fel buffer bech emetteur mayerselch ktar mli 9ader 3lih recepeteur
  tkhayel aymen ysiyi ybenchi 300 bsa7 howa y9ad ghir 3la 200 aya ghadi yetmolesta mala lazem yrigli el window ta3eh ou ydir **linux**
- **Checksum:** ydetecti bih les erreurs, tverifyi ida la données li recevit matbedletch wela tcorruptat
- **Urgent Pointer:** position ta3 nihaya ta3 les données urgentes
# UDP
## Ma3lomat 3la UDP
- Protocol ta3 la couche transport
- **Sans connexion**
- **Simple et rapide**
- **Detection d'erreur**
- **Maydirch segmentation**
## Structure UDP
- Separé en deux parties **Header** et **Data**
![[UDP_HEADER_FORMAT.png]]
# TCP VS UDP
> [!info] TCP vs UDP
> | Caractéristiques | TCP | UDP |
> | :--- | :--- | :--- |
> | Mode de communication | Connecté | Non connecté |
> | Fiabilité | Oui | Non garantie |
> | Numérotation des données | Oui | Non |
> | Réassemblage et remise en ordre | Oui | Non |
> | Retransmission | Oui | Non |
> | Contrôle de flux | Oui | Non |
> | Contrôle de congestion | Oui | Non intégré |
> | Taille de l'en-tête | 20 à 60 octets | 8 octets |
> | Type de transmission | Flux d'octets | Datagrammes |
# SCTP
## Ma3lomat 3la SCTP
- Protocol ta3 la couche transport
- **Orienté connexion et fiable**
- **Orienté message**
- **Sequencing**:  yratab les paquets
- **Detection d'erreur**
- **Controle de flux:** y2adapti le debit ta3o 3la 7sab recepteur
- **Controle de coongestion:** y2adapti le debit ta3 3la 7sab reseau
- **Full-duplex:** tersel ou trecevi men zouj jihat
- **Used for phones**
- **multistreaming et multihoming**
- **SACK**
# UDP vs TCP vs SCTP
> [!info] Comparaison UDP, TCP et SCTP
> | Fonction | UDP | TCP | SCTP |
> | :--- | :--- | :--- | :--- |
> | Connexion | Non | Oui | Oui |
> | Fiabilité | Non | Oui | Oui |
> | Retransmission | Non | Oui | Oui |
> | Contrôle de flux | Non | Oui | Oui |
> | Contrôle congestion | Non | Oui | Oui |
> | Orienté message | Oui | Non | Oui |
> | Multistreaming | Non | Non | Oui |
> | Multihoming | Non | Non | Oui |
> | SACK | Non | Option | Oui |

# Fichiers Utiles
- [[RAV1_TCP_RSID.pdf|TCP]]
- [[RAV1_UDP_SCTP_RSID.pdf|UPD et SCTP]]
- [[RAV1_ENTETE_RSID.pdf|Entete]]