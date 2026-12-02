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

**À terminer / corriger :**
- Le BPM reste à 0 : réglage de l'AD8232 et des électrodes.
- Indicateur de mouvement sur le dashboard.
- Statut en ligne sur le dashboard.

## Bibliothèques firmware

Le document source mentionne :
- RadioLib 7.7.x
- Adafruit SSD1306
- Adafruit GFX
- Wire, SPI et Preferences (bibliothèques de l'environnement ESP32)

Sélectionner la carte ESP32 appropriée dans Arduino IDE (le document indique
un module ESP32 Dev) et installer les bibliothèques nécessaires avant compilation.

## Mise en service

1. Configurer les identifiants OTAA du device dans ChirpStack.
2. Renseigner les valeurs OTAA dans le firmware local.
3. Configurer la passerelle et les services sur le Raspberry Pi.
4. Installer/configurer le broker MQTT et l'intégration MQTT vers Node-RED.
5. Importer l'export complet des flows dans Node-RED.
6. Configurer le décodeur dans le codec du Device Profile / application ChirpStack.
7. Tester le join, les uplinks, le décodage et le dashboard.

Voir les dossiers `chirpstack/`, `node-red/`, `raspberry-pi/` et `docs/`.

## Sécurité — à vérifier avant publication

- Ne jamais publier une **AppKey**, un mot de passe MQTT, un mot de passe SSH,
  un token, une clé privée ou un fichier `.env`.
- Les valeurs OTAA du firmware fourni sont des valeurs nulles de remplacement.
  Configurez les vraies clés uniquement dans votre copie locale.
- Les adresses IP privées et noms d'utilisateurs du document ont été remplacés
  par des paramètres génériques dans les notes.
- Vérifier l'export Node-RED : il peut contenir des identifiants ou des secrets.
- Ne pas publier `flows_cred.json` ni une clé privée SSH.

## Limites du contenu fourni

Le document transmis contient le firmware et le décodeur complets, mais ne
contient pas l'export JSON complet du flow Node-RED : il ne donne qu'un petit
extrait de fonction (`msg.payload = msg.payload.x; return msg;`).
Le flow complet devra donc être exporté depuis Node-RED et ajouté dans
`node-red/` avant de présenter ce dépôt comme contenant tout le projet.

Le document mentionne aussi le câblage et les tests, mais ne fournit pas ici
un schéma de branchement détaillé exploitable.
