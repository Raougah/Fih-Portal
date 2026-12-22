
> La fiche tp: - [[AI_RAV_TP_5.pdf|TP5 VLAN]]
> Packet tracer file: [[AI_RAV_TP_5_vlan.pkt]]
## Partie 1 : Affichage de la configuration de VLAN par défaut

### 1. Afficher tous les VLAN configurés sur S1
En mode privilégié (`#`) (`>enable`) sur le commutateur **S1** :

```ios
S1# show vlan
```
*(Ou `show vlan brief` pour une vue condensée.)*

---

### 2. Avantage de la configuration des VLAN

> [!tip] Réponse
> La mise en place des VLAN apporte principalement **deux avantages** par rapport à la configuration par défaut (où tous les ports sont dans le VLAN 1) :
> - **Segmentation logique et isolation du trafic :** Chaque groupe d'utilisateurs dispose de son propre domaine de diffusion (broadcast), réduisant le trafic inutile et améliorant les performances du réseau.
> - **Sécurité accrue :** Les machines de différents départements/VLAN ne peuvent plus communiquer directement au niveau de la couche 2 sans passer par un routeur ou un commutateur de couche 3 (routage inter-VLAN).

---

## Partie 2 : Configuration des VLAN

### 3. Création et nommage des VLAN sur S1
*(Respecter strictement la casse des noms demandés)*

```ios
S1> enable
S1# configure terminal
S1(config)# vlan 10
S1(config-vlan)# name Faculty/Staff
S1(config-vlan)# vlan 20
S1(config-vlan)# name Students
S1(config-vlan)# vlan 30
S1(config-vlan)# name Guest(Default)
S1(config-vlan)# vlan 99
S1(config-vlan)# name Management&Native
S1(config-vlan)# end
```

---

### 4. Commande d'affichage synthétique (nom, statut et ports)

> [!info] Réponse
> La commande permettant d'afficher uniquement le **numéro, le nom, le statut et les ports associés** de chaque VLAN est :
> ```ios
> show vlan brief
> ```

---

### 5. Création et nommage des VLAN sur S2 et S3

**Sur S2 :**
```ios
S2> enable
S2# configure terminal
S2(config)# vlan 10
S2(config-vlan)# name Faculty/Staff
S2(config-vlan)# vlan 20
S2(config-vlan)# name Students
S2(config-vlan)# vlan 30
S2(config-vlan)# name Guest(Default)
S2(config-vlan)# vlan 99
S2(config-vlan)# name Management&Native
S2(config-vlan)# end
```

**Sur S3 :**
```ios
S3> enable
S3# configure terminal
S3(config)# vlan 10
S3(config-vlan)# name Faculty/Staff
S3(config-vlan)# vlan 20
S3(config-vlan)# name Students
S3(config-vlan)# vlan 30
S3(config-vlan)# name Guest(Default)
S3(config-vlan)# vlan 99
S3(config-vlan)# name Management&Native
S3(config-vlan)# end
```

---

### 6. Vérification sur S2 et S3

```ios
S2# show vlan brief
S3# show vlan brief
```

---

## Partie 3 : Attribution des VLAN aux ports

### 7. Attribution des VLAN aux ports d'accès sur S2

| VLAN | Nom | Interface S2 |
| :--- | :--- | :--- |
| **10** | `Faculty/Staff` | `FastEthernet 0/11` |
| **20** | `Students` | `FastEthernet 0/18` |
| **30** | `Guest(Default)` | `FastEthernet 0/6` |

```ios
S2# configure terminal
S2(config)# interface fastEthernet 0/11
S2(config-if)# switchport mode access
S2(config-if)# switchport access vlan 10
S2(config-if)# interface fastEthernet 0/18
S2(config-if)# switchport mode access
S2(config-if)# switchport access vlan 20
S2(config-if)# interface fastEthernet 0/6
S2(config-if)# switchport mode access
S2(config-if)# switchport access vlan 30
S2(config-if)# end
```

---

### 8. Attribution des VLAN aux ports d'accès sur S3

```ios
S3# configure terminal
S3(config)# interface fastEthernet 0/11
S3(config-if)# switchport mode access
S3(config-if)# switchport access vlan 10
S3(config-if)# interface fastEthernet 0/18
S3(config-if)# switchport mode access
S3(config-if)# switchport access vlan 20
