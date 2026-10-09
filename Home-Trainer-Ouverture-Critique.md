# Home Trainer, ouverture et critique

Cette page prend du recul sur le prototype : comment il s'intègre dans le projet global **Home Trainer**, quelles améliorations sont possibles, et quelles sont ses limites.

---

## 1. Intégration dans le projet Home Trainer

### Ce que CardioTrack apporte au Home Trainer

Le Home Trainer est un vélo d'appartement instrumenté. Notre montage peut en devenir le **module « cardio »** :

| Fonction CardioTrack | Usage sur le Home Trainer |
|---|---|
| Badge RFID | Identifier le **cycliste** et charger son profil (âge, FC max, historique) |
| Bouton start/stop | Démarrer et terminer une **séance d'entraînement** |
| BPM estimé | Afficher la **fréquence cardiaque** et la **zone d'effort** en temps réel |
| Seuil d'alarme | Alerter si la FC dépasse la **FC max** du cycliste (ex. formule 220 − âge) |
| Lampe / buzzer | Signal visuel et sonore pour **ralentir** |
| Messages MQTT | S'intégrer au même broker que les autres modules (vitesse, cadence, puissance, résistance) |

```mermaid
flowchart LR
    CARDIO["Module cardio<br/>(CardioTrack)"] -- "fréquence cardiaque" --> BROKER(("Broker MQTT<br/>Home Trainer"))
    CAPT["Capteurs vélo<br/>(cadence, vitesse, puissance)"] --> BROKER
    BROKER --> NR["Node-RED<br/>(logique de séance)"]
    NR -- "consigne de résistance" --> FREIN["Frein / résistance<br/>du vélo"]
    NR --> DASH["Dashboard<br/>de séance"]
```

Le scénario visé est une **séance guidée par la fréquence cardiaque** : Node-RED compare la FC à la zone cible du cycliste et ajuste automatiquement la résistance du vélo.

### Adaptations nécessaires

1. **Mesure pendant l'effort.** Pédaler crée beaucoup d'**artefacts de mouvement** sur un ECG à électrodes adhésives. Il faudra une ceinture thoracique avec électrodes textiles, ou remplacer l'AD8232 par une **ceinture cardio Bluetooth (BLE)** ou un capteur optique (PPG). Pour une simple fréquence cardiaque, ces solutions sont plus robustes.
2. **Fréquence d'échantillonnage.** 50 Hz suffisent pour un BPM approximatif, mais un ECG exploitable demande **250 à 500 Hz**. À cette cadence, envoyer un message MQTT par échantillon n'est plus possible : il faudra **envoyer les échantillons par paquets** (ex. 25 échantillons par message) ou calculer le BPM directement sur l'Arduino.
3. **Format des topics.** Les topics devront suivre la convention commune du projet, par exemple `hometrainer/<id_velo>/cardio/hr`, avec des messages **JSON** contenant l'identifiant du cycliste et un horodatage.
4. **Broker local.** Un broker public n'est pas adapté à des données de santé. Il faudra passer sur un **broker local** (Mosquitto sur la même machine que Node-RED) avec identifiant et mot de passe.
5. **Identification.** L'UID du badge devra être associé à un **profil utilisateur** (base de données ou fichier) pour retrouver l'âge, la FC max et les zones d'entraînement.
6. **Bouton physique.** Le bouton start/stop pourrait être partagé avec le reste du vélo, ou remplacé par un démarrage automatique dès que le pédalage commence.

---

## 2. Ouverture : améliorations possibles

**Traitement du signal**
- Filtrer le signal ECG (passe-bande 0,5–40 Hz, réjection 50 Hz du secteur) avant la détection des pics.
- Utiliser un algorithme de détection QRS reconnu, comme **Pan-Tompkins**, au lieu d'un simple seuil fixe.
- Lisser le BPM (moyenne glissante sur 5 à 8 battements) et calculer la **variabilité cardiaque (HRV)**.
- Calibrer le seuil automatiquement au début de chaque session.

**Données et historique**
- Enregistrer chaque session (UID, date, durée, BPM min/moyen/max) dans une base de données (**InfluxDB**, SQLite) et afficher l'historique de chaque patient.
- Exporter une session en CSV ou en PDF.

**Matériel**
- Concevoir un **boîtier imprimé en 3D** et un circuit imprimé (PCB) pour remplacer la breadboard.
- Ajouter un petit écran sur l'Arduino pour afficher l'état sans dashboard. La matrice LED intégrée à l'UNO R4 WiFi pourrait déjà afficher un cœur ou le BPM.
- Alimenter le montage sur batterie pour isoler le patient du secteur.

**Système**
- Gérer **plusieurs postes** en parallèle (un topic par appareil).
- Ajouter une notification à distance (e-mail, Telegram) en cas d'alarme.
- Mise à jour du firmware à distance (OTA).

**Défis à relever**
- Obtenir un signal fiable malgré les mouvements et les interférences.
- Garantir la **sécurité et la confidentialité** des données de santé (chiffrement, RGPD).
- Garder une latence faible quand le volume de données augmente.

---

## 3. Critique : limites du système

### Ce qui fonctionne bien
- La machine à états rend l'utilisation claire : impossible de lancer une mesure sans patient identifié.
- Le firmware est entièrement non bloquant et se reconnecte seul après une coupure Wi-Fi ou MQTT.
- L'état de connexion est fiable grâce au heartbeat et au Last Will.
- Le dashboard est lisible et réinitialise tout proprement à la fin d'une session.

### Limites
| Limite | Conséquence |
|---|---|
| **Échantillonnage à 50 Hz** | Les pics R sont mal résolus : le BPM est approximatif et l'ECG affiché est déformé (visible sur le graphe). |
| **Un message MQTT par échantillon** | 50 messages par seconde : charge réseau inutile, et la perte d'un message crée un trou dans le signal. |
| **BPM calculé avec `Date.now()` côté Node-RED** | Le BPM dépend de l'heure d'**arrivée** des messages, pas de l'heure de **mesure**. La latence réseau fausse les intervalles. Il aurait fallu utiliser le champ `time` envoyé par l'Arduino. |
| **Seuil de détection fixe (18)** | Il doit être réajusté selon la personne et le placement des électrodes. |
| **Broker public sans chiffrement** | N'importe qui peut lire les données ou envoyer des commandes sur `health/command`. Inacceptable pour de vraies données de santé. |
| **Identifiants Wi-Fi dans le code** | Risque de fuite si le code est publié. Il faudrait un fichier `secrets.h` exclu du dépôt. |
| **UID RFID non vérifié** | Tout badge est accepté. Il n'y a pas de liste de patients autorisés, et un UID MIFARE Classic peut être copié. |
| **Pas de stockage** | Les données disparaissent à la fin de la session. |
| **Alimentation par USB** | Le patient est relié électriquement à un ordinateur branché sur le secteur. Pour un usage réel, une alimentation isolée (batterie) est indispensable. |

### Ce que nous aurions fait autrement
- **Calculer le BPM sur l'Arduino** et n'envoyer que le BPM (1 message par seconde) et des paquets d'ECG, pour une mesure plus précise et moins de trafic.
- Utiliser un **broker local Mosquitto avec authentification** dès le début.
- Prévoir dès le départ une **convention de topics** compatible avec le projet Home Trainer.
- Stocker les sessions dans une base de données pour pouvoir comparer les mesures.
