# CardioTrack — ECG Health Monitor

## Suivi ECG connecté avec identification RFID

**CardioTrack** est un prototype de suivi ECG connecté basé sur une **Arduino UNO R4 WiFi**. Le système permet d'identifier un patient à l'aide d'un badge RFID, de démarrer une acquisition ECG à l'aide d'un bouton et de transmettre les mesures en temps réel à une interface **Node-RED** via **MQTT**.

Le système estime également la fréquence cardiaque en BPM à partir du signal ECG et peut déclencher une alerte visuelle et sonore lorsque le seuil configuré est atteint.

### Fonctionnement en un coup d'œil

**Badge RFID → Bouton Start → Acquisition ECG → Calcul BPM → Surveillance du seuil → Alarme éventuelle → Bouton Stop**

Le prototype est organisé autour de trois éléments :

* **Arduino UNO R4 WiFi** : acquisition des données et contrôle du matériel ;
* **MQTT** : transport des données entre la carte et le système de supervision ;
* **Node-RED Dashboard** : visualisation, traitement et commande du système.

### Fonctions principales

* identification du patient par badge RFID ;
* acquisition ECG à **50 Hz** ;
* détection de l'état des électrodes ;
* estimation du BPM ;
* affichage de l'ECG en temps réel ;
* affichage de l'état de connexion de l'Arduino ;
* déclenchement d'une alarme par lampe et buzzer ;
* réglage du seuil d'alerte BPM depuis Node-RED ;
* commande manuelle de la lampe et du buzzer ;
* gestion des états de session.

> **Attention :** l'estimation BPM implémentée dans ce prototype est destinée à la démonstration technique et n'est pas un algorithme médical.

## Illustration du prototype

**[À INSÉRER : photo principale du montage complet]**

La photo d'introduction devra idéalement montrer simultanément l'Arduino, le lecteur RFID, le module ECG, le bouton et les éléments d'alerte. Elle doit permettre de comprendre le prototype sans lire le texte.

## Navigation

* [[Project Overview](https://chatgpt.com/c/01---Project-Overview)](01---Project-Overview)
* [[Prerequisites](https://chatgpt.com/c/02---Prerequisites)](02---Prerequisites)
* [[Parts Required](https://chatgpt.com/c/03---Parts-Required)](03---Parts-Required)
* [[Hardware & Wiring](https://chatgpt.com/c/04---Hardware-and-Wiring)](04---Hardware-and-Wiring)
* [[Software & MQTT](https://chatgpt.com/c/05---Software-and-MQTT)](05---Software-and-MQTT)
* [[Node-RED Dashboard](https://chatgpt.com/c/06---Node-RED-Dashboard)](06---Node-RED-Dashboard)
* [[Arduino Code](https://chatgpt.com/c/07---Arduino-Code)](07---Arduino-Code)
* [[Home Trainer & Future Work](https://chatgpt.com/c/08---Home-Trainer-Future-Work-and-Critical-Review)](08---Home-Trainer-Future-Work-and-Critical-Review)
* [[References](https://chatgpt.com/c/References)](References)