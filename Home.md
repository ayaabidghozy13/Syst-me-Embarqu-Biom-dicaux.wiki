# CardioTrack — Moniteur ECG connecté avec identification RFID
<img width="548" height="450" alt="Copie de Challenges Finding ways to keep the team motivated Not enough time for new hobbies Creative blocks" src="https://github.com/user-attachments/assets/4ca49408-7c7a-4993-84d7-7913c37091ee" />



**CardioTrack** est un moniteur cardiaque connecté basé sur un **Arduino UNO R4 WiFi**. Le patient s'identifie avec un **badge RFID**, lance la mesure avec un **bouton**, et son **ECG** s'affiche en direct sur un tableau de bord **Node-RED**, avec une estimation du rythme cardiaque (BPM). Si le BPM dépasse un seuil réglable, une **lampe** et un **buzzer** se déclenchent.



---

## Pages du wiki

| Page | Contenu |
|---|---|
| [Tutoriel complet du projet](Moniteur-ECG-RFID-MQTT) | Aperçu, prérequis, composants, câblage, flow Node-RED, explication du code, démonstration |
| [Code source](Code-source) | Firmware Arduino (PlatformIO), flow Node-RED, organisation du dépôt |
| [Home Trainer, ouverture et critique](Home-Trainer-Ouverture-Critique) | Intégration dans le projet Home Trainer, améliorations futures, limites du système |
| [Références](References) | Datasheets, tutoriels et documentation utilisés |

---

##  En un coup d'œil

| | |
|---|---|
| **Microcontrôleur** | Arduino UNO R4 WiFi |
| **Capteurs** | Module ECG AD8232, lecteur RFID MFRC522 (RC522), bouton poussoir |
| **Actionneurs** | Lampe (LED), buzzer passif |
| **Communication** | Wi-Fi + MQTT (broker public `broker.emqx.io`) |
| **Interface** | Node-RED + FlowFuse Dashboard 2.0 |
| **Fonctions** | Identification patient, ECG temps réel, BPM estimé, alarme réglable, commandes à distance |

##  Équipe

- ABID GHOZZI EYA
- HAMAD WIEM

*Projet réalisé dans le cadre du module IoT — rendu le 11/10/2026.*
