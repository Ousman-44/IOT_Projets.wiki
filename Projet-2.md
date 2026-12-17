# Partie TinyML : détection de chute

Code, flow Node-RED et images : [dossier P2 du dépôt](https://github.com/Ousman-44/IOT_Projets/tree/main/P2). Partie Infrastructure : [Rapport de notre projet](https://github.com/Ousman-44/IOT_Projets/wiki/Rapport-de-notre-projet).


## 1. Thématique et cas d'usage

**Thématique : maintien à domicile et autonomie.** Une personne âgée seule qui chute peut rester longtemps au sol sans aide. Notre système reconnaît une chute à partir d'un accéléromètre, directement sur l'ESP32, et déclenche une alarme que l'aidant doit acquitter.

| Classe | Signification | Alarme |
|---|---|---|
| `Repos_Normal` | assis, debout ou allongé, sans bouger | non |
| `Activite_Normale` | marcher, courir, s'asseoir, se baisser, sauter, trébucher | non |
| `Chute_Detresse` | chute avec impact | **oui**, au-dessus du seuil de confiance |

Un second capteur, l'AD8232 (ECG), a son propre modèle, présenté en section 11. Il ne déclenche pas d'alarme.



## 2. Architecture

<img width="2400" height="1550" alt="9b072bec-a64b-426c-a687-916c090663cc" src="https://github.com/user-attachments/assets/5ee6c78a-faa7-452a-bf92-2c656c667a45" />

### Branchements

| Capteur | Broche du capteur | Broche FireBeetle ESP32 |
|---|---|---|
| MPU6050 | VCC | 3V3 |
| MPU6050 | GND | GND |
| MPU6050 | SCL | SCL (IO22) |
| MPU6050 | SDA | SDA (IO21) |
| AD8232 | 3.3V | 3V3 |
| AD8232 | GND | GND |
| AD8232 | LO- | D3 (IO26) |
| AD8232 | LO+ | D2 (IO25) |
| AD8232 | OUTPUT | A2 (IO34) |

Ces broches sont aussi celles de la partie Infrastructure (liaison avec le nœud de diagnostic sur IO21 et IO22, capteur cardiaque MAX30102 sur IO25 et IO26). Ces éléments sont donc débranchés du nœud principal pendant la partie TinyML.

### Programmes

| Programme | Capteur | Classes | Bibliothèque Edge Impulse |
|---|---|---|---|
| `P2/MCU6050.ino` | MPU6050 | chute, repos, activité | `Detection_Chute_inferencing` |
| `P2/AD8232.ino` | AD8232 | course, marche, repos | `ECG-AD8232_inferencing` |

Chaque programme embarque son propre modèle. Un ESP32 exécute un seul programme à la fois : on téléverse celui du capteur à tester.

Bibliothèques Arduino : Adafruit MPU6050, Adafruit Unified Sensor, Adafruit BusIO, PubSubClient, et le `.zip` du modèle.

### Topics MQTT

| Topic | Contenu |
|---|---|
| `MCU6050/coordonnees` | accélération x, y, z, toutes les 100 ms |
| `tinyml/MCU6050/chute` | confiance de la classe chute |
| `tinyml/MCU6050/repos` | confiance de la classe repos |
| `tinyml/MCU6050/activite` | confiance de la classe activité |
| `AD8232/ECG` | signal ECG brut |
| `AD8232/etat`, `AD8232/LOplus`, `AD8232/LOmoins` | état des électrodes |
| `tinyml/AD8232/course`, `tinyml/AD8232/marche`, `tinyml/AD8232/repos` | confiance des classes du modèle ECG |
| `pilotage/led` | commande de la LED (Node-RED vers Pilotage) |
| `pilotage/bouton` | appui sur le bouton (Pilotage vers Node-RED) |

Message reçu sur `tinyml/MCU6050/repos`, capteur immobile :

```json
{"source":"MCU6050","classe":"repos","classe_modele":"repos_normal","confiance":0.9727,"predite":true,"classe_predite":"repos","inference_ms":11.932,"dsp_ms":11,"classification_ms":1}
```

Vue des topics dans MQTT Explorer :

<img width="1422" height="563" alt="318a9493-148c-4e98-9ce5-74ab3d5f13b8" src="https://github.com/user-attachments/assets/d75d1ddc-70d9-42af-a9b6-ad6e8a523436" />

## 3. Données

### Origine
Jeu open source **SisFall**. Aucune donnée synthétique.

- Auteurs : A. Sucerquia, J. D. López, J. F. Vargas-Bonilla (SISTEMIC, Universidad de Antiquia, Colombie)
- Article : *SisFall: A Fall and Movement Dataset*, Sensors 2017, 17(1), 198, https://doi.org/10.3390/s17010198
- Données : http://sistemic.udea.edu.co/en/research/projects/english-falls/
- Licence : CC BY 4.0
- Contenu : 38 personnes, 19 gestes du quotidien (D01 à D19), 15 types de chutes simulées (F01 à F15)
- Copie utilisée : 4505 fichiers sur les 4510 annoncés

**Pourquoi ce jeu ?** Ses données correspondent à notre capteur.

| | SisFall | Notre montage |
|---|---|---|
| Signal | accéléromètre 3 axes (ADXL345) | accéléromètre 3 axes (MPU6050) |
| Plage | ±16 g | ±16 g |
| Fréquence | 200 Hz, ramenée à 100 Hz | 100 Hz |
| Position | ceinture, devant, Y vers le bas | tenu à la main à hauteur de ceinture |

### Préparation (`P2/outils/preparer_sisfall.py`)
1. **Conversion** : valeurs brutes vers m/s². L'ADXL345 code ±16 g sur 13 bits, donc `a = brut × 32 / 8192 × 9,80665`.
2. **Fréquence** : moyenne de deux mesures voisines, de 200 à 100 Hz.
3. **Découpage** en extraits de 3 s :
   - chutes : 1,25 s avant et 1,75 s après le pic d'accélération (l'impact) ;
   - gestes brefs (s'asseoir, sauter...) : même découpage autour du mouvement le plus fort ;
   - marche, course, escaliers : deux extraits par enregistrement ;
   - repos : passages dont l'écart-type reste sous 0,25 m/s² pendant 3 s.
4. **Écriture** en CSV : `timestamp,accX,accY,accZ`. L'étiquette est au début du nom de fichier.

**Pourquoi découper les chutes ?** Un enregistrement dure 15 s et contient aussi la marche avant et l'immobilité après. Étiqueté en entier « chute », il apprendrait au modèle que rester immobile est une chute. Avec ce découpage, chaque fenêtre de 2 s contient l'impact.

SisFall n'a pas de classe « repos » : nous l'avons constituée avec les passages immobiles des gestes D07 à D17.

### Répartition

| Extraits de 3 s | Repos_Normal | Activite_Normale | Chute_Detresse | Total |
|---|---|---|---|---|
| Entraînement (30 personnes) | 1321 | 1413 | 1138 | 3872 (79 %) |
| Test (8 autres personnes) | 355 | 380 | 300 | 1035 (21 %) |

La séparation est faite **par personne** : le modèle est donc testé sur des gens qu'il n'a jamais vus. Sinon, il pourrait réussir en reconnaissant la façon de bouger d'une personne.

### Import dans Edge Impulse
*Data acquisition > Upload data* : dossier `training` en catégorie Training, dossier `testing` en catégorie Testing, étiquette déduite du nom de fichier.

<img width="760" height="806" alt="data_acquisition" src="https://github.com/user-attachments/assets/fa26565e-5b4e-4c3d-ade5-3d6e6db89209" />

Après l'import : 4907 extraits de 3 s, soit 4 h 05 min 21 s de mesures, répartis en 3872 pour l'entraînement et 1035 pour le test (79 % / 21 %).

## 4. Conception de la chaîne (impulse)

| Bloc | Réglage | Raison |
|---|---|---|
| Fenêtre | 2000 ms, soit 200 mesures × 3 axes | assez long pour contenir un impact |
| Pas | 500 ms | 3 fenêtres par extrait à l'entraînement, donc plus d'exemples |
| Traitement | Spectral Analysis | une chute se distingue par sa force et ses fréquences |
| Apprentissage | Classification | 3 classes |

<img width="1540" height="817" alt="create_impulse" src="https://github.com/user-attachments/assets/ae4fe179-d4c6-4e71-82ce-21d21b8f90af" />

### Traitement du signal
Spectral Analysis remplace 600 valeurs par 39 caractéristiques (13 par axe), avec une FFT de longueur 16 et sans filtre :
- **RMS** : force moyenne du mouvement. Presque nulle au repos, élevée lors d'un impact.
- **Asymétrie et kurtosis** : forme du signal. Un pic isolé donne une kurtosis forte, une marche régulière une kurtosis faible.
- **Puissance par bande de fréquences** : marcher concentre l'énergie dans les basses fréquences, un choc l'étale.

<img width="746" height="653" alt="feature_explorer" src="https://github.com/user-attachments/assets/d910e6d0-ba52-4340-97b5-e28e30ee288d" />

Le Feature explorer montre trois groupes bien séparés. `Repos_Normal` est nettement isolé, car un capteur immobile donne une énergie presque nulle. `Activite_Normale` est la classe la plus étalée : elle regroupe des gestes très différents, de la marche au saut. Quelques points se mélangent entre `Activite_Normale` et `Chute_Detresse` : certains gestes brusques, comme trébucher ou s'asseoir vite, peuvent ressembler à un impact. Quelques activités se trouvent aussi dans le groupe du repos, probablement des gestes lents. Cette vue est une projection en 2D de 39 caractéristiques : elle donne une tendance, pas une mesure de performance.

## 5. Entraînement

Réseau : 39 entrées, Dense 20, Dense 10, 3 sorties (softmax), soit 1 043 paramètres.

| Hyperparamètre | Valeur |
|---|---|
| Époques (*training cycles*) | 100 |
| Taux d'apprentissage | 0,0005 |
| Précision en validation (int8) | 96,4 % |
| Perte en validation | 0,13 |

<img width="741" height="848" alt="entrainement_validation" src="https://github.com/user-attachments/assets/2d1b52cf-8429-4a5e-a605-8a6512eef902" />

En validation, le modèle reconnaît 98,3 % des fenêtres de chute, et seulement 0,4 % des fenêtres d'activité sont prises pour une chute. La principale confusion est `Activite_Normale` classée en `Repos_Normal` (7,6 %) : certains gestes lents contiennent des moments presque immobiles. Sur la vue ci-dessous, ce sont les points rouges du groupe de droite.

<img width="730" height="457" alt="data_explorer" src="https://github.com/user-attachments/assets/d7fb3383-5fe3-48f8-b996-12a8bf4dbf80" />

Les données de validation sont tirées du jeu d'entraînement et peuvent venir des mêmes personnes. Le vrai test est donc celui de la section 6.

## 6. Évaluation sur le jeu de test

Précision du modèle int8, celui de la carte : **94,91 %**, sur 8 personnes absentes de l'entraînement. L'écart avec la validation (96,4 %) est faible : le modèle fonctionne aussi sur des personnes qu'il ne connaît pas.

<img width="745" height="813" alt="test_int8" src="https://github.com/user-attachments/assets/9a98fb95-ebba-4654-b5bf-ede655b2e4bc" />

**Analyse des erreurs**
- **Chutes : 98,8 % des fenêtres sont reconnues**, 1,2 % sont prises pour une activité. C'est l'erreur la plus grave, et l'une des plus rares.
- **Activité prise pour une chute : 2,2 %.** Ce sont les fausses alarmes possibles, probablement des gestes brusques (trébucher, sauter, s'asseoir vite) qui provoquent aussi un choc.
- **Activité prise pour du repos : 8,5 %.** C'est la confusion la plus fréquente : un geste lent contient des moments presque immobiles. Elle ne déclenche pas d'alarme.
- **Repos pris pour une activité : 2,3 %.** Sans conséquence non plus.
- **Chute et repos ne sont jamais confondus.**

Pour limiter les fausses alarmes, l'alarme exige en plus une confiance minimale.

L'erreur la plus grave est la chute manquée. La plus gênante est la fausse alarme, car l'aidant finit par ne plus réagir.

## 7. Optimisation

La quantification int8 remplace les nombres de 32 bits par des entiers de 8 bits. Estimations d'Edge Impulse pour un ESP32 à 240 MHz, avec EON Compiler :

| | float32 | int8 |
|---|---|---|
| Précision de test | 95,33 % | 94,91 % |
| Latence (caractéristiques + classifieur) | 50 ms (47 + 3) | 48 ms (47 + 1) |
| RAM | 3,1 Ko | 3,1 Ko |
| Flash (classifieur) | 14,7 Ko | 15,1 Ko |

<img width="845" height="687" alt="deployment" src="https://github.com/user-attachments/assets/f53a1f63-b642-4bb7-929d-8fac7cb1825e" />

La quantification rend le classifieur plus rapide, mais la latence totale change à peine : presque tout le temps est pris par le calcul des caractéristiques, qui reste le même. La RAM est identique et la Flash n'est pas réduite. Notre réseau est très petit (1 043 paramètres), donc il y a peu à gagner : la quantification est surtout utile pour de gros modèles. La précision baisse de 0,4 point.

Les deux versions conviennent à notre usage. Nous avons retenu l'int8, plus rapide sur le classifieur. Dans les deux cas, une décision prend environ 50 ms, alors que chaque fenêtre dure 2 s.

## 8. Export et intégration

1. *Deployment > Arduino library*, Quantized (int8), Build.
2. Arduino IDE : *Croquis > Inclure une bibliothèque > Ajouter la bibliothèque .ZIP*.
3. Ouvrir `P2/MCU6050.ino`, renseigner le Wi-Fi et l'adresse du broker, puis téléverser.

| Partie du code | Rôle |
|---|---|
| `setup()` | démarre le MPU6050 (plage ±16 g, filtre 44 Hz) et lance la tâche MQTT |
| `acquerirFenetre()` | remplit une fenêtre de 2 s : 200 mesures de 3 axes, à 100 Hz. Remet aussi les axes X et Y dans le même sens que SisFall, car notre capteur est monté tourné d'un quart de tour |
| `executerTinyML()` | appelle `run_classifier()`, affiche la classe, la confiance et le temps d'inférence |
| `tacheMQTT()` | gère le Wi-Fi et MQTT dans une tâche séparée, pour ne pas retarder les mesures |
| `publierPrediction()` | publie un message JSON par classe |
| `publierCoordonnees()` | publie l'accélération toutes les 100 ms |

Les mesures et les prédictions passent d'une tâche à l'autre par des files FreeRTOS. Tout le calcul est fait sur l'ESP32 : le PC sert seulement à lire le moniteur série.

Le programme traite une fenêtre, puis recommence : il donne une prédiction environ toutes les 2 s.

## 9. Test sur la carte

| Mesure | Valeur |
|---|---|
| Temps d'inférence (Serial Monitor) | **12 ms** (traitement du signal 11 ms, classification 1 ms) |
| Flash utilisée (fin de compilation) | **[À COMPLÉTER]** |
| RAM utilisée (fin de compilation) | **[À COMPLÉTER]** |

**Conditions** : le capteur n'est pas porté. Il est tenu à la main à hauteur de ceinture, et la chute est imitée par un mouvement rapide vers un coussin.

| Geste (10 essais chacun) | Bien reconnus |
|---|---|
| Capteur immobile | 10 / 10 |
| Marche, capteur tenu contre soi | 9 / 10 |
| Chute imitée sur un coussin | 9 / 10 |

**Comparaison avec Edge Impulse**

| | Edge Impulse | Sur notre carte |
|---|---|---|
| Traitement du signal | 47 ms (estimation) | 11 ms |
| Classification | 1 ms (estimation) | 1 ms |
| Total | 48 ms (estimation) | 12 ms |

La carte est environ 4 fois plus rapide que l'estimation, et l'inférence représente moins de 1 % de la durée d'une fenêtre (2 s). Capteur immobile, le modèle répond `repos_normal` avec 89,84 % de confiance, et 0 % pour la chute.

<img width="508" height="718" alt="bcd42a41-755d-4737-a489-718e7663359a" src="https://github.com/user-attachments/assets/b59ca933-71c1-4fb8-810c-baa820e48839" />

## 10. Node-RED et alarme

Nous avons ajouté un onglet **TinyML** au dashboard Node-RED, en complément de la partie Infrastructure. Le flow centralise les données des ESP32 via le broker MQTT hébergé sur le Raspberry Pi.

### Fonctionnement du flow

Le flow Node-RED est organisé autour de quatre fonctionnalités principales :

- **Acquisition des signaux bruts :** affichage en temps réel des accélérations sur les axes X, Y et Z du MPU6050, ainsi que du signal ECG de l'AD8232.
- **Visualisation des prédictions TinyML :** affichage des niveaux de confiance des trois classes de chaque modèle sous forme de jauges et de diagrammes circulaires, de la classe prédite ainsi que des temps d'inférence, de traitement du signal et de classification.
- **Historique des détections :** conservation des 20 dernières prédictions avec l'heure, le capteur, la classe prédite, la confiance et le temps d'inférence.
- **Gestion de l'alarme :** analyse des informations reçues et transmission d'une commande MQTT vers l'ESP32 de pilotage.

L'inférence est réalisée directement sur les ESP32 à l'aide des modèles exportés depuis Edge Impulse. Node-RED ne réalise aucun calcul d'inférence : il supervise les résultats et applique la logique de déclenchement de l'alarme.

### Gestion de l'alarme

Le nœud Function **Gestion alarme** prend en compte trois informations :

| Topic MQTT | Information |
| --- | --- |
| `tinyml/MCU6050/chute` | Détection et confiance de la classe chute |
| `AD8232/etat` | État de connexion des électrodes du capteur ECG |
| `pilotage/toggle` | Activation ou désactivation du mode de surveillance |

Lorsque la surveillance est activée, l'alarme se déclenche si une chute est prédite avec une confiance supérieure ou égale à **80 %**, ou si les électrodes de l'AD8232 sont déconnectées. Le seuil permet de limiter les déclenchements liés aux prédictions peu confiantes. Le modèle ECG ne déclenche pas d'alarme à partir des classes repos, marche ou course : seule la déconnexion des électrodes constitue ici une alerte technique.

```mermaid
flowchart TD
    A["MPU6050 : chute prédite<br/>Confiance ≥ 80 %"] --> C{"OU"}
    B["AD8232 : électrodes<br/>déconnectées"] --> C
    C --> E{"ET"}
    D["Bouton : surveillance ON"] --> E
    E --> F["Alarme active"]
    F --> G["Dashboard : affichage de l'alerte"]
    F --> H["MQTT : pilotage/led = ON"]
    H --> I["ESP32 Pilotage : LED allumée"]
    J["Appui sur le bouton : passage à OFF"] --> K["Acquittement de l'alarme"]
    K --> L["MQTT : pilotage/led = OFF"]
    L --> M["ESP32 Pilotage : LED éteinte"]
```

*Logique de déclenchement et d'acquittement de l'alarme.*

Lors du déclenchement de l'alarme, Node-RED publie la commande `ON` sur le topic `pilotage/led`. L'ESP32 de pilotage reçoit cette commande et allume la LED connectée au GPIO 26. Une alerte indiquant la cause du déclenchement apparaît également sur le dashboard.

### Acquittement de l'alarme

L'alarme reste active même si la situation ayant provoqué son déclenchement disparaît. L'utilisateur doit appuyer sur le bouton physique connecté au GPIO 27 pour acquitter l'alarme.

Cet appui fait passer le mode de surveillance à `OFF`. Node-RED réinitialise alors l'alarme et envoie la commande `OFF` sur le topic `pilotage/led`. Un nouvel appui permet de réactiver la surveillance.

| Mode de surveillance | Situation | État attendu de la LED |
| --- | --- | --- |
| OFF | Toutes situations | Éteinte |
| ON | Situation normale, sans alarme préalable | Éteinte |
| ON | Chute prédite avec 95 % de confiance | Allumée |
| ON | Chute prédite avec 50 % de confiance, ECG connecté, sans alarme préalable | Éteinte |
| ON | Électrodes ECG déconnectées | Allumée |
| ON | Retour à la normale après une alarme | Allumée jusqu'à acquittement |
| Passage à OFF | Acquittement par le bouton | Éteinte |

### Dashboard TinyML

L'interface, réalisée avec FlowFuse Dashboard 2.0, est divisée en cinq groupes :

| Groupe | Informations affichées |
| --- | --- |
| Pilotage et alarme | Mode de surveillance, état du bouton, connexion de l'ESP32 Pilotage, état des électrodes, commande LED et motif de l'alarme |
| Signaux bruts | Courbes d'accélération X, Y et Z et signal ECG brut |
| TinyML — Accélération | Classes chute, repos et activité, niveaux de confiance, prédiction et temps de calcul |
| TinyML — ECG | Classes course, marche et repos, niveaux de confiance, prédiction et temps de calcul |
| Historique des détections | Tableau des 20 dernières prédictions |

**Limite :** l'indicateur LED affiche la dernière commande MQTT envoyée, et non une mesure de l'état physique de la LED. Il ne permet donc pas de détecter un faux contact. Ce prototype ne constitue pas un dispositif médical.

## 11. Modèle ECG avec l'AD8232

### Objectif et classes

Le modèle de chute (sections 3 à 9) observe **le corps** de la personne. Ce second modèle observe **le cœur** : à partir du signal ECG de l'AD8232, il reconnaît le niveau d'effort cardiaque.

| Classe | Situation | Rôle |
|---|---|---|
| `repos` | personne assise, au calme | situation **normale** |
| `marche` | effort léger | situation normale |
| `course` | effort intense | situation à surveiller chez un patient cardio-vasculaire |

L'intérêt est de **croiser** ce que dit le cœur avec ce que dit le corps (voir « Utilisation dans le projet ») : un cœur qui bat « comme en course » alors que le corps est immobile peut signaler une tachycardie au repos.

### Origine des données

Aucune donnée n'a été collectée par le groupe : nous utilisons un jeu de données open source.

| Élément | Valeur |
|---|---|
| Nom | Glasgow University ECG Database (**GUDB**) : *High precision ECG Database with annotated R peaks, recorded and filmed under realistic conditions* |
| Auteurs | L. Howell et B. Porr, Université de Glasgow (2018) |
| Lien | http://researchdata.gla.ac.uk/716/ (miroir : https://github.com/berndporr/ECG-GUDB) |
| DOI | 10.5525/gla.researchdata.716 (miroir GitHub : 10.5281/zenodo.10925419) |
| Licence | CC BY 4.0 (utilisation libre, à condition de citer les auteurs) |
| Sujets | 25 personnes (numérotées 00 à 24) |
| Activités | 5 tâches de 2 minutes : assis, test de maths sur tablette, marche sur tapis, course sur tapis, vélo à bras |
| Voies | Einthoven II et III (câbles), et ceinture thoracique (≈ V2-V1) |
| Fréquence | 250 Hz, 24 bits |
| Particularités | signaux bruts (non filtrés, couplage DC), pics R annotés, vidéos des sujets |

**Pourquoi ce jeu de données :**
- même fréquence que notre acquisition sur l'ESP32 (**250 Hz**, une lecture toutes les 4 ms) ;
- des activités qui correspondent aux classes du modèle de chute (repos, activité) ;
- toutes les classes sont **démontrables en direct** (s'asseoir, marcher, courir sur place), contrairement à un jeu de données de maladies cardiaques.

### Préparation des données

**Correspondance entre les activités GUDB et nos classes :**

| Activité GUDB | Classe | Gardée ? |
|---|---|---|
| `sitting` | `repos` | ✅ |
| `walking` | `marche` | ✅ |
| `jogging` | `course` | ✅ |
| `maths` | — | ❌ difficile à distinguer de `repos` et à démontrer |
| `hand_bike` | — | ❌ pas d'équivalent dans le modèle de chute |

**Étapes :** toute la préparation est faite par le script Python `prepare_ecg_gudb.py` (bibliothèques numpy et scipy).

1. **Voie :** extraction de la dérivation **Einthoven II** (bras droit – jambe gauche), la plus proche de notre montage à 3 électrodes.
2. **Filtrage :** passe-bande **0,5 à 40 Hz** (Butterworth d'ordre 2, causal), comme le filtre analogique intégré à la carte AD8232. Il retire la dérive lente de la ligne de base, car GUDB est enregistré sans filtre.
3. **Découpage :** **fenêtres de 4 s** (1 000 points à 250 Hz) avec un **pas de 2 s**. Deux fenêtres voisines se chevauchent de moitié, ce qui double le nombre d'exemples sans inventer de données.
4. **Normalisation :** **z-score de chaque fenêtre** (on retire la moyenne, puis on divise par l'écart-type), puis écrêtage à ±6. GUDB est en volts alors que l'ESP32 donne des valeurs de 0 à 4 095 : après normalisation, les deux sont à la même échelle. **La même opération devrait être faite sur l'ESP32** avant l'inférence (voir les limites).
5. **Export** en CSV (`timestamp` en ms, `ecg`), **un fichier par fenêtre**, nommé `<classe>.s<sujet>_w<fenêtre>` (exemple : `repos.s24_w57`). Edge Impulse lit le label dans le début du nom de fichier.
6. Import dans Edge Impulse (projet `ECG-AD8232`, cible **FireBeetle ESP32**).

**Séparation entraînement / test par personne.** Pour mesurer la capacité du modèle à reconnaître des personnes **jamais vues**, aucun sujet n'apparaît des deux côtés :

| | Sujets | Fenêtres | repos | marche | course |
|---|---|---|---|---|---|
| Entraînement | 20 sujets (00 à 24 sauf ceux du test) | 3 397 (79,6 %) | 1 097 | 1 140 | 1 160 |
| Test | **03, 08, 13, 18, 23** | 870 (20,4 %) | 290 | 290 | 290 |

Les classes sont **équilibrées**, il n'a donc pas été nécessaire de pondérer les classes à l'entraînement.

### Chaîne Edge Impulse et entraînement

**[Capture : conception de la chaîne (Create impulse)]**

| Bloc | Paramètres |
|---|---|
| Time series data | fenêtre **4 000 ms**, pas 4 000 ms (chaque échantillon = une fenêtre), **250 Hz**, axe `ecg` |
| Spectral Analysis | filtre **passe-bas 40 Hz** (ordre 6), FFT **1 024 points**, log du spectre activé, chevauchement des trames FFT activé → **169 caractéristiques** |
| Classification | réseau dense **169 → 20 → 10 → 3** |

**Choix du traitement du signal : trois versions essayées**

| Version | Filtre | FFT | Observation |
|---|---|---|---|
| v0 | aucun | 256 | FFT trop grossière : une case ≈ 1 Hz ≈ **60 BPM**, impossible de séparer 70 et 110 BPM |
| v1 | passe-haut 0,5 Hz | 1 024 | parmi les 5 caractéristiques les plus importantes, **3 sont autour de 50 Hz** (49,93-50,17 Hz, 50,66-50,9 Hz, 51,15-51,39 Hz) |
| **v2 (retenue)** | **passe-bas 40 Hz** | 1 024 | les caractéristiques à 50 Hz disparaissent |

**Le problème du 50 Hz (v1).** 50 Hz n'est pas un signal cardiaque : c'est le **parasite du réseau électrique** (GUDB a été enregistré au Royaume-Uni). Son intensité varie selon l'activité (tapis roulant, câbles en mouvement). Le modèle apprenait donc l'**environnement d'enregistrement**, ce qui ne se retrouverait pas sur notre AD8232. Le passe-bas à 40 Hz supprime ce parasite tout en gardant l'information utile de l'ECG. Le filtre de la préparation (ordre 2) ne l'atténuait que faiblement, d'où ce second filtre, d'ordre 6, dans Edge Impulse.

**[Capture : Feature importance v1 (avec 50 Hz)]**

**Caractéristiques les plus importantes après correction (v2) :**

| Rang | Caractéristique | Interprétation |
|---|---|---|
| 1 | Kurtosis | signal plus ou moins « pointu » : pics QRS nets au repos, noyés dans le bruit en course |
| 2 | RMS | amplitude moyenne du signal |
| 3 | Skewness | asymétrie du signal |
| 4 | Spectral Power 2,56-2,81 Hz | **154 à 169 BPM** : la fréquence cardiaque en course |
| 5 | Spectral Power 0,61-0,85 Hz | 37 à 51 BPM : plutôt respiration ou dérive lente |

**[Capture : Feature importance v2]**

**Feature explorer.** `repos` forme un groupe assez bien séparé. `marche` et `course` restent mélangées : leurs fréquences cardiaques se recouvrent, surtout entre une marche rapide et une course lente.

**[Capture : Feature explorer v2]**

L'option « Improve low frequency resolution », qui aurait affiné l'analyse autour de la fréquence cardiaque, n'a pas pu être utilisée : avec une FFT de 1 024, Edge Impulse exige au moins 5 120 points par fenêtre, alors que nos fenêtres en ont 1 000.

**Hyperparamètres d'entraînement :**

| Paramètre | Valeur |
|---|---|
| Époques | **[À VÉRIFIER par Ela]** |
| Taux d'apprentissage | 0,0005 |
| Taille de lot | 32 |
| Validation | 20 % (tirée au hasard parmi les fenêtres d'entraînement) |
| Augmentation de données | **[À VÉRIFIER par Ela]** |
| Profilage int8 | activé |

**Résultats en validation :** précision **78,8 %**, perte 0,95, AUC 0,92, F1 pondéré 0,79.

| Vraie classe ↓ / Prédite → | course | marche | repos | F1 |
|---|---|---|---|---|
| course | **80,8 %** | 13,7 % | 5,6 % | 0,82 |
| marche | 12,4 % | **72,2 %** | 15,4 % | 0,74 |
| repos | 2,9 % | 12,7 % | **84,4 %** | 0,81 |

**[Capture : Last training performance]**

### Résultats et analyse des erreurs

**Résultats sur le jeu de test (5 sujets jamais vus) : précision 69,1 %** (AUC 0,86, précision pondérée 0,71, rappel pondéré 0,69, F1 pondéré 0,69).

| Vraie classe ↓ / Prédite → | course | marche | repos | F1 |
|---|---|---|---|---|
| course | **66,9 %** | 29,7 % | 3,4 % | 0,78 |
| marche | 4,1 % | **52,4 %** | 43,5 % | 0,54 |
| repos | 1,0 % | 11,0 % | **87,9 %** | 0,75 |

**[Capture : Model testing]**

**Analyse :**
- **Écart validation / test (78,8 % → 69,1 %).** La validation est tirée au hasard parmi les fenêtres d'entraînement : elle contient des fenêtres des **mêmes personnes**. Le test porte sur des personnes **nouvelles**. L'écart montre que la fréquence et la forme de l'ECG varient beaucoup d'une personne à l'autre.
- **`marche` est la classe la plus difficile (F1 = 0,54).** Elle est confondue avec `repos` dans 43,5 % des cas : chez certains sujets, la marche sur tapis n'accélère que peu le cœur. Elle se situe entre les deux autres classes, ce qui la rend ambiguë dans les deux sens.
- **`repos` et `course` ne se confondent presque jamais** (1,0 % et 3,4 %). Pour une alarme basée sur l'effort cardiaque, c'est le point important : les **fausses alarmes** (un repos pris pour une course) sont rares.
- **Erreurs concentrées sur un sujet.** Plusieurs fenêtres `repos` du sujet **23** sont classées `course` : ce sujet a probablement un signal ou une fréquence cardiaque au repos atypique. C'est une limite des modèles entraînés sur peu de personnes (20 sujets).

**Améliorations essayées :**

| Essai | Modification | Précision de test | F1 `marche` | Repos pris pour course |
|---|---|---|---|---|
| 0 | Chaîne v2 de base | 69,1 % | 0,54 | 1,0 % |
| 1 | **[À COMPLÉTER par Ela : StandardScaler ou Dropout ?]** | 68,7 % | 0,52 | **6,6 %** |

L'essai 1 améliore la détection de `course` (66,9 % → 74,5 %) mais **multiplie par 6 les fausses alarmes** sur une personne au repos, et dégrade `marche` (52,4 % → 44,1 %). Pour un système d'alerte, c'est un mauvais compromis.

**Optimisation (estimations Edge Impulse pour la FireBeetle ESP32, compilateur EON activé) :**

| | Spectral features | Classifieur int8 | Classifieur float32 |
|---|---|---|---|
| Latence | 40 ms | **1 ms** | 6 ms |
| RAM | 16,6 Ko | **1,5 Ko** | 1,9 Ko |
| Flash | — | **17,6 Ko** | 24,8 Ko |
| Total | | **41 ms, 16,6 Ko de RAM** | 46 ms, 16,6 Ko de RAM |
| Précision (test) | | **68,39 %** | 68,74 % |

La quantification **int8** divise le temps du classifieur par 6 et réduit sa Flash de 29 %, pour une perte de précision de seulement **0,35 point** (68,74 % en float32 contre 68,39 % en int8). Ces deux précisions sont celles du **modèle déployé, celui de l'essai 1**. L'effet sur le total reste faible, car c'est le **traitement du signal** (FFT de 1 024 points) qui domine. Le modèle complet utilise environ 3 % de la RAM de l'ESP32 (≈ 520 Ko).

### Utilisation dans le projet

**Le modèle est embarqué sur l'ESP32**, dans son propre programme `P2/AD8232.ino` (bibliothèque `ECG-AD8232_inferencing`, version int8 avec EON). Comme pour le modèle de chute, **on téléverse le programme du capteur à tester** : les deux modèles ne tournent pas en même temps. Les bibliothèques Arduino d'Edge Impulse de deux projets différents utilisent les mêmes noms de fonctions (`run_classifier()`, `EI_CLASSIFIER_…`) et entrent en conflit à la compilation. Edge Impulse propose une fusion « multi-impulse », mais son bloc de déploiement est réservé aux comptes Enterprise (un script open source existe : `edgeimpulse/multi-impulse-deployment-block`).

**Câblage** (voir section 2) : OUTPUT → A2 (IO34), LO+ → D2 (IO25), LO− → D3 (IO26), 3.3V → 3V3, GND → GND. Pour se rapprocher de GUDB, les électrodes sont placées en **dérivation II** : RA sous la clavicule droite, LA en bas à gauche du ventre, RL en bas à droite.

**Fonctionnement de `P2/AD8232.ino` :**

| Partie du code | Rôle |
|---|---|
| `acquerirFenetre()` | lit l'AD8232 à la fréquence du modèle (`EI_CLASSIFIER_INTERVAL_MS`, soit **250 Hz**) jusqu'à remplir le buffer de **1 000 valeurs** (4 s). Abandonne la fenêtre si une électrode est décollée ou si l'échantillonnage prend du retard |
| `executerTinyML()` | lance `run_classifier()`, affiche sur le Serial Monitor la confiance de chaque classe, la **classe prédite**, la **confiance** et les **temps d'inférence** (total, traitement du signal, classification) |
| `tacheMQTT()` | tâche FreeRTOS séparée : gère le Wi-Fi et MQTT sans ralentir l'acquisition. Les données passent par des files (`fileECG`, `fileEtat`, `filePrediction`) |
| `publierPrediction()` | publie un message JSON par classe sur `tinyml/AD8232/course`, `tinyml/AD8232/marche` et `tinyml/AD8232/repos` |
| `publierEtat()` | publie l'état des électrodes sur `AD8232/etat`, `AD8232/LOplus` et `AD8232/LOmoins` ; aucune prédiction n'est publiée si une électrode est décollée |

Exemple de message publié (valeurs d'exemple) :

```json
{"source":"AD8232","classe":"course","classe_modele":"course","confiance":0.9100,"predite":true,"classe_predite":"course","inference_ms":41.000,"dsp_ms":40,"classification_ms":1}
```

**Perspective : fusion avec le modèle de chute.** Si les deux modèles tournaient ensemble, Node-RED pourrait croiser ce que disent le corps et le cœur : un cœur plus « intense » que le corps est suspect.

| Corps (MPU6050) ↓ / Cœur (ECG) → | repos | marche | course |
|---|---|---|---|
| Repos | ✅ RAS | 🟠 surveillance | 🚨 alarme critique (tachycardie au repos) |
| Activité | ✅ RAS | ✅ RAS | 🟠 surveillance |
| Chute | 🔴 alarme | 🔴 alarme | 🚨 alarme critique |

Un délai de récupération de 2 à 3 minutes après une activité éviterait les fausses alarmes, car le cœur reste rapide quelques minutes après l'effort.

**Limites propres au modèle ECG :**
- capteurs différents (amplificateur Attys de GUDB contre AD8232) ;
- **échelle du signal** : le programme actuel donne au modèle les valeurs brutes de l'ADC (0 à 4 095), alors que le modèle a été entraîné sur des fenêtres normalisées (z-score). Les prédictions sur la carte peuvent donc être faussées. Correction identifiée : normaliser chaque fenêtre sur l'ESP32 (z-score, puis écrêtage à ±6) avant `run_classifier()` ;
- fenêtres de 4 s qui se suivent sans se chevaucher : une prédiction toutes les 4 s environ, et une résolution d'environ 15 BPM, juste pour séparer `repos` et `marche` ;
- fréquence cardiaque très variable d'une personne à l'autre (exemple du sujet 23) ;
- ce système n'est **pas un dispositif médical** : il signale une situation à vérifier, il ne pose pas de diagnostic.

## 12. Limites

- Les chutes de SisFall sont simulées, surtout par de jeunes adultes : ce ne sont pas de vraies chutes de personnes âgées.
- Le capteur de SisFall n'est pas le nôtre, et notre test est fait à la main : il prouve que la chaîne fonctionne, pas qu'elle détecterait toutes les chutes réelles.
- Le capteur doit être dans le même sens qu'à l'entraînement.
- Les fenêtres de 2 s se suivent sans se chevaucher : un impact peut tomber entre deux fenêtres ou tout au bord.
- Trébucher, sauter ou s'allonger très vite peut déclencher une fausse alarme.
- Le mouvement perturbe fortement l'ECG. Le système ne détecte ni arythmie, ni infarctus : ce n'est pas un dispositif médical.
- L'immobilité après la chute n'est pas vérifiée.
- Sans Wi-Fi, l'inférence continue mais l'alarme n'est pas transmise.