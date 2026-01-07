

Description
Ce projet consiste à concevoir et déployer une **infrastructure réseau d'entreprise multisite simulée** avec Cisco Packet Tracer. L'objectif est de garantir une **segmentation logique** des flux réseau, une **haute disponibilité** grâce à l'agrégation de liens, et une **communication contrôlée** entre les différents services et sites distants.

## 🛠️ **Technologies Utilisées**
- **VLANs** : Segmentation logique des services (Utilisateurs 1, 2, 3, Administration)
- **EtherChannel (LACP)** : Agrégation de liens entre switches pour redondance et bande passante
- **Router-on-a-Stick** : Routage inter-VLAN via sous-interfaces sur R1
- **Routage Statique WAN** : Interconnexion des sites distants avec le siège

## 🗺️ **Topologie et Adressage IP**

### **VLANs (Site Siège)**
| VLAN | Usage           | Réseau IP       | Masque            | Passerelle (R1)  |
|------|-----------------|-----------------|-------------------|------------------|
| 10   | Utilisateurs 1  | 172.18.10.0     | 255.255.255.240   | 172.18.10.14     |
| 20   | Utilisateurs 2  | 172.18.20.0     | 255.255.255.240   | 172.18.20.14     |
| 30   | Utilisateurs 3  | 172.18.30.0     | 255.255.255.240   | 172.18.30.14     |
| 50   | VLAN Natif      | 172.18.50.0     | 255.255.255.240   | 172.18.50.14     |
| 60   | Administration  | 172.18.60.0     | 255.255.255.240   | 172.18.60.14     |

### **Sites Distants (WAN)**
| Site | Réseau          | PC IP          | Routeur IP      |
|------|-----------------|----------------|-----------------|
| PC7  | 10.0.30.160/28  | 10.0.30.161    | R2: 10.0.30.174 |
| PC8  | 10.0.30.128/27  | 10.0.30.129    | R3: 10.0.30.158 |

### **Liaisons Inter-Routeurs**
| Liaison  | Réseau          | R1        | R2        | R3        |
|----------|-----------------|-----------|-----------|-----------|
| R1 - R2  | 10.0.30.176/30  | .177      | .178      | -         |
| R1 - R3  | 10.0.30.180/30  | .181      | -         | .182      |
| R2 - R3  | 10.0.30.184/30  | -         | .185      | .186      |

## ⚙️ **Configuration**

### **Switches (S1 & S2)**
- Création des VLANs (10, 20, 30, 50, 60)
- Affectation des ports d'accès aux VLANs correspondants
- Configuration de l'EtherChannel (LACP) sur les ports Fa0/20 et Fa0/21
- Mise en place du trunk sur Port-channel1 avec VLAN natif 50

### **Routeur R1 (Router-on-a-Stick)**
- Activation de l'interface FastEthernet0/0 sans adresse IP
- Création des sous-interfaces pour chaque VLAN (Fa0/0.10 à Fa0/0.60)
- Encapsulation dot1Q et attribution des adresses IP des passerelles
- Configuration des interfaces série pour les liaisons WAN

### **Routeurs R2 & R3 (Sites Distants)**
- Configuration des interfaces LAN pour les PCs distants
- Configuration des interfaces série pour les liaisons point-à-point
- Ajout des routes statiques (dont une route par défaut vers R1)

## 🧪 **Tests et Validation**
- **Ping inter-VLAN** : Communication entre PC1 (VLAN 10) et PC5 (VLAN 20)
- **Traceroute intersites** : Vérification du chemin PC1 → PC8 via R1 → R3
- **Accessibilité de gestion** : Ping depuis R1 vers l'interface SVI de S2 (172.18.60.2)
- **Vérification des tables de routage** : Confirmation des routes statiques et connectées

## 🎯 **Objectifs Atteints**
- ✅ **Segmentation logique** efficace via VLANs
- ✅ **Haute disponibilité** avec EtherChannel opérationnel
- ✅ **Communication inter-VLAN** contrôlée via Router-on-a-Stick
- ✅ **Interconnexion multisites** garantie par le routage statique
- ✅ **Administration centralisée** du réseau

## 👨‍💻 **Auteur**
**Youssef lamine**  
  
*Encadré par : Prof. Azeddine KHIAT*  
*Année universitaire : 2025/2026*

