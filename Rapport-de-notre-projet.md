# Projet Systèmes Embarqués Biomédicaux — ESP32, MQTT & Node-RED

## 1. Introduction rapide
En une à deux phrases : **que fait le prototype**, **quelles données il mesure/traite**, et **quelle action ou visualisation il produit** (ex. : *« Ce prototype mesure la température et l'humidité via un capteur Grove DHT22 sur ESP32, publie les données sur un broker MQTT et affiche un tableau de bord temps réel sous Node-RED avec alerte visuelle. »*).

![Photo du prototype en fonctionnement](../hardware/photos/prototype-overview.jpg)
*Caption : Prototype câblé et alimenté montrant l'ESP32, les capteurs et le retour d'état.*

---

## 2. Project Overview (Aperçu général)
Explique ici l'architecture globale du système de bout en bout :
1. **Acquisition (Edge / ESP32) :** lecture des capteurs / entrées utilisateur.
2. **Transport (Réseau / MQTT) :** connexion Wi-Fi, topics `publish` et `subscribe`, format des messages (JSON ou valeur brute).
3. **Traitement & Supervision (Node-RED) :** réception, traitement/seuils, dashboard, éventuelles commandes retour vers l'ESP32.
![alt]("C:\Users\louis\OneDrive\Images\Captures d’écran\Capture d'écran 2026-11-26 164706.png")

---

## 3. Prérequis
Listez ici les outils nécessaires et les liens tutoriels utilisés par l'équipe :
* **Environnement ESP32 (Arduino IDE / PlatformIO) :** support carte ESP32 installé, gestionnaire de bibliothèques prêt.
* **Broker MQTT :** adresse/port du broker (ex. broker local TP ou public), identifiants si utilisés.
  * *Référence :* [ESP32 MQTT Publish Subscribe with Arduino IDE (Random Nerd Tutorials)](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/)
* **Node-RED :** installation locale ou serveur TP, dashboard (`node-red-dashboard` ou `@flowfuse/node-red-dashboard`).
  * *Référence :* [Documentation officielle Node-RED — Getting Started](https://nodered.org/docs/getting-started/)

---

## 4. Parts Required (Composants nécessaires)

### Modules, capteurs et actionneurs
| Composant / Référence exacte | Rôle dans le projet | Interface / Broches ESP32 | Lien / Datasheet |
| :--- | :--- | :--- | :--- |
| Carte de développement ESP32 | Microcontrôleur Wi-Fi & logique | — | [Lien ref] |
| Grove DHT22 (ou autre capteur/lecteur) | Mesure T° / Humidité (ou badge RFID) | `GPIO XX` | [Lien ref] |

### Autres composants et connectique
* Boutons poussoirs / interrupteurs (préciser pull-up / pull-down)
* Résistances (valeurs en $\Omega$, ex. $220\ \Omega$, $10\ \text{k}\Omega$)
* Potentiomètres / LEDs / buzzers / relais
* Câbles dupont / adaptateur Grove / breadboard / alimentation

---

## 5. Fonctionnement du cœur du circuit & Schémas électriques

### Principe de fonctionnement
Décris brièvement comment le circuit fonctionne (alimentation $3.3\text{ V}$ vs $5\text{ V}$, logique des entrées/sorties, sécurité électrique, anti-rebond ou temporisation si pertinent).

### Schémas électriques simplifiés
Réalisés sur **Wokwi** (`https://wokwi.com/`) ou **Cirkit Designer** (`https://app.cirkitdesigner.com/project`) :

![Schéma électrique ESP32 et capteurs](../hardware/schemas/schema-electrique-wokwi.png)
*Schéma électrique simplifié : connexions d'alimentation, masse commune (GND) et broches GPIO.*

---

## 6. Flow Node-RED
Explique le rôle de chaque groupe de nœuds (*nodes*) dans le flow (`nodered/flow.json`) :
* **Entrée MQTT (`mqtt in`) :** abonnement aux topics et décodage (`JSON` ou `number`).
* **Logique (`function` / `switch`) :** filtrage, calcul, seuils d'alerte, mise en forme.
* **Sortie (`dashboard` / `mqtt out`) :** affichage gauges/graphes et envoi de commandes.

![Capture d'écran du flow Node-RED](../nodered/screenshots/nodered-flow.png)
*Flow Node-RED complet montrant l'enchaînement des nœuds.*

---

## 7. Explications sur le code (points primordiaux)
> **Objectif :** aller à l'essentiel pour qu'un élève ISIS puisse reprendre `esp32/main_mqtt.ino` et `nodered/flow.json` rapidement. Pas besoin de commenter chaque ligne évidente.

* **Configuration Wi-Fi & MQTT + Topics :** où modifier le SSID, le mot de passe, l'adresse du broker et les noms de topics.
* **Connexion / reconnexion (`reconnect()` / boucle principale) :** comment l'ESP32 gère une coupure Wi-Fi ou MQTT sans bloquer le reste.
* **Publication & réception (`callback` MQTT) :** structure du payload envoyé et traitement des messages entrants.
* **Lecture capteurs / pilotage actionneurs :** temporisation non bloquante (`millis()`) plutôt que de longs `delay()`.