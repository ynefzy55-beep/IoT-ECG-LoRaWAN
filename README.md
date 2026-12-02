# Projet IoT — Surveillance ECG et mouvement par LoRaWAN

## Présentation

Projet de surveillance combinant une carte **LILYGO T3-S3 (ESP32-S3 / SX1262)**,
un capteur ECG **AD8232**, un accéléromètre/gyroscope **MPU6050**, LoRaWAN OTAA,
ChirpStack, MQTT, Node-RED et un Raspberry Pi utilisé comme passerelle / serveur.

Le firmware acquiert le signal ECG, affiche sa courbe sur l'écran OLED et mesure
le mouvement. Les données sont transmises par LoRaWAN vers ChirpStack, puis
peuvent être exploitées via MQTT et Node-RED.

## Architecture

1. **ESP32 LILYGO T3-S3** : acquisition ECG et mouvement, affichage OLED, uplinks LoRaWAN.
2. **LoRaWAN EU868 / OTAA** : transport des mesures.
3. **Passerelle LoRa + Raspberry Pi** : réception radio et services réseau.
4. **ChirpStack** : gestion LoRaWAN et décodage du payload.
5. **MQTT** : acheminement des données vers Node-RED.
6. **Node-RED / FlowFuse Dashboard 2.0** : visualisation des mesures.

## Structure du dépôt

- `firmware/esp32/esp32_ecg_mpu_lorawan.ino` : firmware ESP32 extrait du document fourni.
- `chirpstack/codec/decodeUplink.js` : décodeur JavaScript ChirpStack.
- `node-red/` : emplacement réservé à l'export JSON complet des flows Node-RED.
- `raspberry-pi/` : notes et commandes d'exploitation du Raspberry Pi.
- `docs/` : format du payload, état des tests et informations complémentaires.

## Format du payload LoRaWAN

FPort : **1** — longueur : **8 octets**.

| Octet(s) | Donnée | Format |
|---|---|---|
| 0 | BPM | uint8 |
| 1–2 | Accélération X | int16 big-endian, mg |
| 3–4 | Accélération Y | int16 big-endian, mg |
| 5–6 | Accélération Z | int16 big-endian, mg |
| 7 | Mouvement | 0 ou 1 |

Le firmware prévoit un uplink périodique d'environ 15 secondes et une alerte
de mouvement avec un intervalle minimum de 5 secondes entre alertes.

L'ECG n'est pas envoyé en continu par LoRaWAN : la courbe est affichée sur
l'OLED et le tableau de bord est destiné notamment au BPM et à son historique.

## État du projet indiqué dans le document source

**Validé :**
- Join OTAA.
- Réception des uplinks dans ChirpStack.
- Décodage du payload.
- Acheminement MQTT.
- Dashboard Node-RED avec jauges X/Y/Z et BPM, et historique du BPM.



## Bibliothèques firmware

Le document source mentionne :
- RadioLib 7.7.x
- Adafruit SSD1306
- Adafruit GFX
- Wire, SPI et Preferences (bibliothèques de l'environnement ESP32)


## Mise en service

1. Configurer les identifiants OTAA du device dans ChirpStack.
2. Renseigner les valeurs OTAA dans le firmware local.
3. Configurer la passerelle et les services sur le Raspberry Pi.
4. Installer/configurer le broker MQTT et l'intégration MQTT vers Node-RED.
5. Importer l'export complet des flows dans Node-RED.
6. Configurer le décodeur dans le codec du Device Profile / application ChirpStack.
7. Tester le join, les uplinks, le décodage et le dashboard.

Voir les dossiers `chirpstack/`, `node-red/`, `raspberry-pi/` et `docs/`.




