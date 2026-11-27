# Projet Systèmes Embarqués Biomédicaux — ESP32, MQTT & Node-RED

## 1. Introduction rapide
En une à deux phrases : **que fait le prototype**, **quelles données il mesure/traite**, et **quelle action ou visualisation il produit** (ex. : *« Ce prototype mesure la température et l'humidité via un capteur Grove DHT22 sur ESP32, publie les données sur un broker MQTT et affiche un tableau de bord temps réel sous Node-RED avec alerte visuelle. »*).
<img width="1235" height="902" alt="Capture d&#39;écran 2026-11-26 170359" src="https://github.com/user-attachments/assets/99183313-6fa6-458d-9953-3df9a22da3f1" />

---


## 2. Project Overview (Aperçu général)
Explique ici l'architecture globale du système de bout en bout :
1. **Acquisition (Edge / ESP32) :** lecture des capteurs / entrées utilisateur.
2. **Transport (Réseau / MQTT) :** connexion Wi-Fi, topics `publish` et `subscribe`, format des messages (JSON ou valeur brute).
3. **Traitement & Supervision (Node-RED) :** réception, traitement/seuils, dashboard, éventuelles commandes retour vers l'ESP32.
<img width="891" height="483" alt="Capture d&#39;écran 2026-11-26 164706" src="https://github.com/user-attachments/assets/7b73d97d-1f3f-49ed-914c-581d4d74f71f" />

---

## 3. Prérequis
Listez ici les outils nécessaires et les liens tutoriels utilisés par l'équipe :
* **Environnement ESP32 (Arduino IDE / PlatformIO) :** support carte ESP32 installé, gestionnaire de bibliothèques prêt.
* **Broker MQTT :** adresse/port du broker (ex. broker local TP ou public), identifiants si utilisés.
  * *Référence :* [ESP32 MQTT Publish Subscribe with Arduino IDE (Random Nerd Tutorials)](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)
* **Node-RED :** installation locale ou serveur TP, dashboard (`node-red-dashboard` ou `@flowfuse/node-red-dashboard`).
  * *Référence :* [Documentation officielle Node-RED — Getting Started](https://nodered.org/docs/getting-started/)
* Module FIE4-1-IDSNS-6 - Architectures temps réel

---

## 4. Composants nécessaires

### 3 * ESP 32
<img width="931" height="626" alt="image" src="https://github.com/user-attachments/assets/b9669481-831c-4e0c-a608-ecd269601042" />
* 1 Bread Board
<img width="1218" height="458" alt="image" src="https://github.com/user-attachments/assets/66e01b2d-f0f1-44b2-aeeb-b270b405333e" />
* 1 capteur HT11
<img width="234" height="223" alt="image" src="https://github.com/user-attachments/assets/43761044-e714-4450-a394-f75b69e0bb05" />
* 1 capteur de rithme cadiaque digital
<img width="92" height="87" alt="image" src="https://github.com/user-attachments/assets/7955ef9c-b24f-4ea7-bfe4-2aaa578fecc1" />
* 1 raspberry pi
<img width="460" height="296" alt="image" src="https://github.com/user-attachments/assets/f515ec38-2bf9-4d5c-b5b9-cfd8b1848c5c" />




---

## 5. Fonctionnement du cœur du circuit & Schémas électriques

### Principe de fonctionnement
Le système repose sur trois ESP32 qui assurent différentes fonctions :
- Le nœud principal récupère les données des capteurs : température, humidité, fréquence cardiaque et saturation en oxygène (SpO₂). Il transmet ces mesures au Raspberry Pi via MQTT.
- Le nœud de diagnostic communique avec le nœud principal via le bus I2C pour vérifier son état de fonctionnement et détecter les éventuelles erreurs.
- Le nœud de pilotage possède un bouton physique et une LED. Le bouton permet d'activer ou de désactiver la surveillance de l'humidité.
Le Raspberry Pi héberge le broker MQTT et Node-RED, qui permettent de centraliser, traiter et afficher les données en temps réel.

Lorsque la surveillance est activée, Node-RED compare l'humidité mesurée à un seuil défini de 60 %. Si ce seuil est atteint ou dépassé, une commande MQTT est envoyée au nœud de pilotage pour allumer la LED. Dans le cas contraire, ou lorsque la surveillance est désactivée, la LED reste éteinte.

Le système permet ainsi de combiner l'acquisition de données biomédicales, le diagnostic des équipements et le déclenchement automatique d'une alerte visuelle.
### Schémas électriques simplifiés
Réalisés sur **Wokwi** (`https://wokwi.com/`) ou **Cirkit Designer** (`https://app.cirkitdesigner.com/project`) :

![Schéma électrique ESP32 et capteurs](../hardware/schemas/schema-electrique-wokwi.png)
*Schéma électrique simplifié : connexions d'alimentation, masse commune (GND) et broches GPIO.*

---

## 6. Flow Node-RED
Le flow Node-RED est divisé en trois parties principales : l’affichage des mesures, le pilotage automatique de la LED et la surveillance du système.
1. Acquisition et affichage des données
Les nœuds MQTT in permettent de récupérer les données publiées par l’ESP32 principal sur le broker MQTT :
- sante/temperature : température ambiante.
- sante/humidite : taux d’humidité.
- sante/bpm : fréquence cardiaque.
- sante/spo2 : saturation en oxygène.
Chaque nœud est relié à un graphique (chart) permettant de visualiser l’évolution des mesures en temps réel sur le Dashboard Node-RED.
2. Pilotage automatique de la LED
Le nœud pilotage/toggle récupère l’état du bouton physique. Le switch LED status permet également d’activer ou de désactiver la surveillance depuis le Dashboard.

Le nœud Function Seuil humidite analyse les deux informations et applique la règle suivante :
Bouton en mode OFF -> LED toujours éteinte
Bonton en mode ON -> LED allumée si le seuil fixé à 60 est dépassé
La commande est ensuite envoyée à l’ESP32 de pilotage via le nœud MQTT out nommé pilotage/led.

Le nœud Inject Clignotement led permet également de déclencher manuellement le clignotement de la LED, indépendamment du seuil d’humidité.
3. Surveillance de l’état du système
Les deux derniers nœuds MQTT permettent de récupérer des informations sur le nœud de pilotage :
- pilotage/bouton : indique si le bouton physique est appuyé ou relâché.
- pilotage/etat : indique si l’ESP32 est connecté (online) ou déconnecté (offline) du broker MQTT.
Ces informations sont affichées sur le Dashboard grâce aux nœuds ui_text.
4. Débogage
Les nœuds Inject et Debug situés en haut du flow permettent de tester manuellement l’envoi et la réception de messages au sein de Node-RED.

En résumé, Node-RED joue le rôle d’un superviseur centralisé : il réceptionne les données des ESP32, les affiche en temps réel, applique une logique de décision et transmet les commandes aux actionneurs via MQTT.

<img width="923" height="722" alt="image" src="https://github.com/user-attachments/assets/9d87ee1f-dc98-4f38-8dbb-136702fa8cf3" />


---

## 7. Explications sur le code (points primordiaux)
1. Code du nœud principal (ESP32 esclave I2C)
Ce programme assure l’acquisition des données des capteurs et leur transmission.
- Acquisition des mesures : récupération de la température et de l’humidité avec le DHT11, ainsi que de la fréquence cardiaque et de la SpO₂ avec le MAX30102.
- Communication MQTT : connexion au Wi-Fi et publication des mesures vers le Raspberry Pi toutes les deux secondes.
- Gestion des erreurs : détection des problèmes de connexion, des capteurs débranchés, de l’absence de doigt ou des mesures hors limites.
- Communication I2C : construction d’une trame de 20 octets contenant les mesures, les codes d’erreur, la mémoire disponible et le temps de fonctionnement. Cette trame est envoyée au nœud de diagnostic lorsqu’il la demande.
- Gestion temporelle : utilisation de millis() pour cadencer les différentes opérations sans utiliser de délais systématiques.
2. Code du nœud de diagnostic (ESP32 maître I2C)
Ce programme fonctionne comme une valise de diagnostic permettant de contrôler l’état du nœud principal.
- Initialisation I2C : configuration des broches SDA et SCL et interrogation de l’esclave à l’adresse 0x55 toutes les secondes.
- Vérification de la communication : contrôle de la présence de l’esclave et de la réception des 20 octets attendus.
- Vérification de la trame : contrôle de l’identifiant 0xAA et du checksum calculé par XOR pour détecter les erreurs de transmission.
- Interprétation des erreurs : conversion des codes d’erreur reçus en messages compréhensibles.
- Affichage : présentation des mesures, des erreurs, de la mémoire libre et du temps de fonctionnement dans le moniteur série.
Ce nœud fonctionne indépendamment du Wi-Fi et permet donc de diagnostiquer le système même en cas de panne réseau.
3. Code du nœud de pilotage (ESP32 LED et bouton)
Ce programme assure la gestion du bouton physique et le pilotage de la LED à distance.
- Connexion réseau : connexion au Wi-Fi et au broker MQTT, avec reconnexion automatique en cas de coupure.
- Gestion du bouton : détection des appuis et des relâchements avec un anti-rebond de 30 ms. Chaque appui inverse le mode ON/OFF de la surveillance.
- Commande de la LED : réception des instructions MQTT ON, OFF ou BLINK envoyées par Node-RED.
- Surveillance de la connexion : publication de l’état online ou offline grâce au mécanisme MQTT Last Will.
- Clignotement : utilisation de millis() pour faire clignoter la LED sans bloquer les autres opérations.