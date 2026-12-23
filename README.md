# VoIP_DoualaFin

Environnement VoIP d'entreprise sous GNS3 avec Asterisk, pour la societe fictive de microfinance DoualaFin.

TP de l'unite d'enseignement Technologie VoIP, ENSPD (Universite de Douala), cycle ingenieur, niveau 5.

- Realise par : Souleymane Sibinoum Foba (matricule 24G01130)
- Axe : Genie Reseaux et Telecommunications
- Sous la supervision de : Pr Theophile Fozin Fozin
- Annee : 2026 - 2027

## Contenu du depot

| Fichier | Description |
|---|---|
| TP_SOULEYMANE_Rapport_VoIP_DoualaFin.pdf | Rapport complet du projet |
| VoIP_DoualaFin.gns3project | Projet GNS3 portable (routeur, commutateur, Asterisk, telephones) |
| sip-appel-600.pcapng | Appel vers le test d'echo |
| sip-appel-101-201.pcapng | Appel direct de 101 vers 201 |
| sip-file-attente-800-ok.pcapng | File d'attente : trois appels reussis |
| sip-file-attente-800-echec.pcapng | File d'attente : essai avec marquage DSCP |
| sip-transfert-aveugle.pcapng | Transfert d'appel (REFER) |
| sip-conference-900.pcapng | Conference a trois postes |

## Architecture

- Cinq VLAN : 10 DIRECTION, 20 COMMERCIAL, 30 SUPPORT-IT, 50 SERVEURS, 100 VOIX
- Routeur R1 (Cisco c3745) : routage inter-VLAN (router-on-a-stick), serveur DHCP, qualite de service
- Commutateur SW1 (Cisco IOU L2) : VLAN et trunk 802.1Q
- Serveur Asterisk 23.5.0 (PJSIP) dans un conteneur Docker, adresse 192.168.50.10
- Quatre telephones logiciels pjsua (101, 201, 202, 301) dans des conteneurs Docker

Services : file d'attente (800), groupe d'appel (801), conference (900), test d'echo (600), interception (*8), transfert d'appel.

## Utilisation

### Prerequis

- GNS3 2.2 avec la GNS3 VM installee et demarrable
- Une connexion Internet au premier demarrage : GNS3 telecharge les images Docker publiques andrius/asterisk:latest et andrius/pjsua:latest

### Mise en service

1. Dans GNS3, menu File, puis Import portable project, et choisir VoIP_DoualaFin.gns3project.
2. Cliquer sur le bouton vert Play pour demarrer tous les equipements, puis attendre environ une minute.
3. Dans la console de chaque PC (double-clic), taper : `ip dhcp`
4. Dans la console de chaque telephone, taper la commande du tableau ci-dessous.
5. Dans la console d'Asterisk, verifier : `asterisk -rx "pjsip show contacts"` (quatre contacts Avail).

| Telephone | Commande |
|---|---|
| tel101 | `sh /app/phone.sh 101 Pass101` |
| tel201 | `sh /app/phone.sh 201 Pass201` |
| tel202 | `sh /app/phone.sh 202 Pass202` |
| tel301 | `sh /app/phone.sh 301 Pass301` |

### Passer des appels

Dans la console d'un telephone enregistre :

| Touche | Action |
|---|---|
| m puis Entree | Passer un appel : taper sip:201@192.168.50.10, puis Entree |
| a puis Entree | Repondre a un appel entrant : taper 200, puis Entree |
| h puis Entree | Raccrocher |
| x puis Entree | Transferer l'appel en cours : taper l'adresse SIP du destinataire |

Numeros utiles : 800 (file d'attente), 900 (conference), 600 (test d'echo), 801 (groupe d'appel).

Pour capturer les messages SIP : clic droit sur le lien entre Asterisk-1 et IOU1, puis Start capture.

### En cas de probleme

- Un telephone s'arrete avec Segmentation fault : retaper sa commande de demarrage. Ne pas utiliser Ctrl+C dans un telephone en marche.
- Plus aucun ping ne passe entre les VLAN : sur R1, taper `show interfaces fastEthernet0/0`. Si packets input n'evolue plus, supprimer puis recreer le cable entre R1 et IOU1 dans GNS3.
- Un telephone affiche sending discover en boucle : le lien est coupe ou le routeur n'est pas encore demarre. Attendre ou corriger le lien.

## Limites connues

- La politique de qualite de service QOS-VOIX est definie sur R1 mais non appliquee a l'interface : elle provoquait des deconnexions des conferences dans le simulateur.
- Les telephones demandent une commande de demarrage a chaque lancement du projet.
