# projet-reseau-VLAN
Projet de réseau segmenté avec VLANs et routage statique
Objectifs
Mettre en place un réseau segmenté avec VLANs, trunking, EtherChannel et routage statique entre trois routeurs (R1, R2, R3) et plusieurs VLANs.

 Plan d’adressage IP
| VLAN       | Sous-réseau     | Masque            | Passerelle (R1)   |
|------------|------------------|-------------------|-------------------|
| 10         | 172.18.10.0      | 255.255.255.240   | 172.18.10.14      |
| 20         | 172.18.20.0      | 255.255.255.240   | 172.18.20.14      |
| 30         | 172.18.30.0      | 255.255.255.240   | 172.18.30.14      |
| 50 (Natif) | 172.18.50.0      | 255.255.255.240   | 172.18.50.14      |
| 60 (Admin) | 172.18.60.0      | 255.255.255.240   | 172.18.60.14      |

| Lien série | Réseau         | Masque          | IP R1       | IP R2 / R3  |
| ---------- | -------------- | --------------- | ----------- | ----------- |
| R1 – R2    | 10.0.30.176/30 | 255.255.255.252 | 10.0.30.177 | 10.0.30.178 |
| R1 – R3    | 10.0.30.180/30 | 255.255.255.252 | 10.0.30.181 | 10.0.30.182 |
| R2 – R3    | 10.0.30.184/30 | 255.255.255.252 | 10.0.30.185 | 10.0.30.186 |


| Réseau | Sous-réseau    | Nombre d’hôtes | Routeur (passerelle) |
| ------ | -------------- | -------------- | -------------------- |
| PC7    | 10.0.30.160/28 | 10             | R2 (10.0.30.174)     |
| PC8    | 10.0.30.128/27 | 20             | R3 (10.0.30.158)     |

##  Étapes d’installation / déploiement 
1. **Prérequis** 
- Cisco Packet Tracer version 8.2 ou supérieure. 
- Notions de base sur:
Création et configuration de VLANs.
Routage inter-VLAN (router-on-a-stick).
Configuration d’EtherChannel.
Routage statique sur Cisco.
Trunking, EtherChannel et routage statique. 

2. **Ouverture** 
- Ouvrir le fichier `projet-final.pkt` dans Packet Tracer. 

3. **Configuration** 
- Charger les scripts de configuration des routeurs et switches (`configs/`). 
- Vérifier les VLANs avec : ```bash Switch# show vlan brief ``` 
- Vérifier les trunks : ```bash Switch# show interfaces trunk ``` 

4. **Exemples de commandes utiles**
Vérifier les VLANs sur un switch :
bash
Switch# show vlan brief

Vérifier les interfaces trunk :
bash
Switch# show interfaces trunk

Vérifier l’état des interfaces :
bash
Router# show ip interface brief

5. **Validation** 
- Tester la connectivité avec : 
```bash PC> ping 172.18.20.1 PC> ping 10.0.30.158 ``` 
- Vérifier les tables de routage : 
```bash Router# show ip route ```


6. **Résultats attendus**
Les PC du VLAN 10 doivent communiquer avec ceux du VLAN 20 via R1 (router-on-a-stick).

Les PC du VLAN 30 doivent accéder aux PC du VLAN 10 et 20.

Les PC du site PC7 (R2) doivent joindre les VLANs derrière R1.

Les PC du site PC8 (R3) doivent joindre les VLANs derrière R1.

La gestion (VLAN 60) doit permettre l’administration des switches.

## Fichier Packet Tracer

Cliquez ici pour télécharger la simulation réseau :  
👉 [Télécharger le fichier Packet Tracer](Projet_Final.pkt)



Auteur:
Projet réalisé par **Ndeye aram SARR- Maimouna DIONE** – Année universitaire 2025/2026.
