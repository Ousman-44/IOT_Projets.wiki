# Partie TinyML : détection de chute

Code, flow Node-RED et images : [dossier P2 du dépôt](https://github.com/Ousman-44/IOT_Projets/tree/main/P2). Partie Infrastructure : [Rapport de notre projet](https://github.com/Ousman-44/IOT_Projets/wiki/Rapport-de-notre-projet).


## 1. Thématique et cas d'usage

**Thématique : maintien à domicile et autonomie.** Une personne âgée seule qui chute peut rester longtemps au sol sans aide. Notre système reconnaît une chute à partir d'un accéléromètre, directement sur l'ESP32, et déclenche une alarme que l'aidant doit acquitter.

| Classe | Signification | Alarme |
|---|---|---|
| `Repos_Normal` | assis, debout ou allongé, sans bouger | non |
| `Activite_Normale` | marcher, courir, s'asseoir, se baisser, sauter, trébucher | non |
| `Chute_Detresse` | chute avec impact | **oui**, si la confiance est d'au moins 0,80 |

Le rythme cardiaque (ECG, AD8232) est affiché en complément. Il n'entre pas dans le modèle et ne déclenche pas d'alarme.

**Pourquoi sur la carte ?** L'accélération brute ne quitte pas l'ESP32 : seul le résultat est envoyé. C'est plus rapide, plus économe en réseau et plus respectueux de la vie privée.

## 2. Architecture

<img width="2400" height="1560" alt="architecture_tinyml" src="https://github.com/user-attachments/assets/762ef2ca-e71d-4dc7-bdf1-864dcadb3a40" />

| Topic MQTT | De | Vers | Exemple |
|---|---|---|---|
| `tinyml/prediction` | Nœud principal | Node-RED | `{"classe":"Repos_Normal","confiance":0.97,"inference_ms":14.2,"numero":12,"electrodes":true,"bpm":72}` |
| `tinyml/etat` | Nœud principal | Node-RED | `{"actif":true}` (modèle et MPU6050 en marche) |
| `sante/etat` (existant) | Nœud principal | Node-RED | `online` ou `offline` |
| `tinyml/alarme/etat` | Node-RED | Pilotage | `{"active":true}` (message conservé par Mosquitto) |
| `tinyml/alarme/acquit` | Pilotage | Node-RED | `{"acquit":true}` |

| Élément (nœud principal) | Broche du module | Broche FireBeetle ESP32 |
|---|---|---|
| MPU6050 | SDA, SCL | D2 (IO25), D3 (IO26), partagées avec le MAX30102 |
| AD8232 | OUTPUT | A2 (IO34) |
| AD8232 | LO+, LO- | D4 (IO27), D7 (IO13) |
| Les deux | alimentation | 3V3, GND |

**Choix de câblage.** L'ESP32 n'a que deux bus I2C. Le premier (IO21, IO22) relie déjà le nœud principal au nœud de diagnostic. Le MPU6050 partage donc le second avec le capteur cardiaque MAX30102 : c'est possible car leurs adresses sont différentes (0x68 et 0x57). Un verrou (mutex) empêche deux lectures simultanées sur ce bus.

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
| Position | ceinture, devant, Y vers le bas | tenu à hauteur de ceinture, Y vers le bas |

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
| Pas | 500 ms | 3 fenêtres par extrait, une décision toutes les 0,5 s |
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

Pour réduire les fausses alarmes, la carte fait la moyenne de 3 fenêtres successives, et l'alarme exige une confiance d'au moins 0,80.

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

Les deux versions conviennent à notre usage. Nous avons retenu l'int8, plus rapide sur le classifieur. Dans les deux cas, une décision prend environ 50 ms, alors que nous en prenons une toutes les 500 ms.

## 8. Export et intégration

1. *Deployment > Arduino library*, Quantized (int8), Build.
2. Arduino IDE : *Croquis > Inclure une bibliothèque > Ajouter la bibliothèque .ZIP*.
3. Dans `P2/noeud_principal/tinyml.h`, vérifier le nom de la bibliothèque (`Detection_Chute_inferencing.h`) et passer `MODELE_PRET` à 1.
4. Téléverser `noeud_principal.ino`. Il contient toute la partie Infrastructure ; les ajouts sont marqués `[TINYML]`.

| Fichier ou fonction | Rôle |
|---|---|
| `acquisition.h` | tâche prioritaire : lit les capteurs 100 fois par seconde, même pendant l'inférence |
| `bpm.h` | calcule le rythme cardiaque, renvoie 0 s'il n'est pas fiable |
| `tinymlDemarrer()` | appelée à la fin de `setup()`, lance les mesures |
| `tinymlBoucle()` | appelée à la fin de `loop()` : remplit la fenêtre de 2 s, puis la décale de 0,5 s après chaque décision |
| `predire()` | appelle `run_classifier()`, lisse le résultat, l'affiche et le publie |

**Lissage** : la décision est la moyenne des probabilités des 3 dernières fenêtres. Une fenêtre isolée mal classée ne suffit pas à déclencher l'alarme.

**Filtrage de l'ECG** : 1000 lectures par seconde, moyennées sur 20 ms. C'est une période exacte du 50 Hz, donc le parasite du secteur s'annule.

## 9. Test sur la carte

| Mesure | Valeur |
|---|---|
| Temps d'inférence (Serial Monitor) | **[À COMPLÉTER]** ms |
| Flash utilisée (fin de compilation) | **[À COMPLÉTER]** |
| RAM utilisée (fin de compilation) | **[À COMPLÉTER]** |

**Conditions** : le capteur n'est pas porté. Il est tenu à la main à hauteur de ceinture, Y vers le bas, et la chute est imitée par un mouvement rapide vers un coussin.

| Geste (10 essais chacun) | Bien reconnus |
|---|---|
| Capteur immobile | **[À COMPLÉTER]** / 10 |
| Marche, capteur tenu contre soi | **[À COMPLÉTER]** / 10 |
| Chute imitée sur un coussin | **[À COMPLÉTER]** / 10 |

**Comparaison avec Edge Impulse : [À COMPLÉTER]** (meilleur ou moins bon que sur le jeu de test, et pourquoi).

**[À COMPLÉTER : capture du Serial Monitor]**

## 10. Node-RED et alarme

Le nouvel onglet **TinyML** s'ajoute aux onglets existants, qui ne sont pas modifiés.

1. L'ESP32 publie une prédiction toutes les 0,5 s.
2. Si la classe est `Chute_Detresse` avec une confiance d'au moins 0,80, Node-RED active l'alarme : bannière rouge, ligne dans l'historique, message vers le Pilotage.
3. La LED du Pilotage clignote.
4. Un appui sur le bouton envoie l'acquittement. Node-RED coupe l'alarme, puis la LED s'éteint.

Pendant une alarme, la LED clignote en priorité sur la commande `pilotage/led`, et l'appui sert à acquitter sans changer `pilotage/toggle`. En dehors d'une alarme, le nœud Pilotage fonctionne comme avant.

La LED ne s'éteint qu'après la confirmation de Node-RED : la carte et le dashboard affichent toujours le même état. Après un acquittement, une pause de 3 s évite que la même chute relance l'alarme.

**[À COMPLÉTER : capture du flow et du dashboard, avec et sans alarme]**

## 11. Modèle ECG avec l'AD8232

**[À COMPLÉTER par Ela]**

### Objectif et classes
**[À COMPLÉTER par Ela]**

### Origine des données
**[À COMPLÉTER par Ela : nom du jeu, lien, auteurs, licence, nombre de personnes, fréquence]**

### Préparation des données
**[À COMPLÉTER par Ela : format, découpage en fenêtres, répartition entraînement / test]**

### Chaîne Edge Impulse et entraînement
**[À COMPLÉTER par Ela : blocs, paramètres, époques, captures]**

### Résultats et analyse des erreurs
**[À COMPLÉTER par Ela : précision sur le jeu de test, matrice de confusion, classes qui se confondent et pourquoi]**

### Utilisation dans le projet
**[À COMPLÉTER par Ela : modèle embarqué ou non sur l'ESP32, et pourquoi]**

## 12. Limites

- Les chutes de SisFall sont simulées, surtout par de jeunes adultes : ce ne sont pas de vraies chutes de personnes âgées.
- Le capteur de SisFall n'est pas le nôtre, et notre test est fait à la main : il prouve que la chaîne fonctionne, pas qu'elle détecterait toutes les chutes réelles.
- Le capteur doit être dans le même sens qu'à l'entraînement.
- Trébucher, sauter ou s'allonger très vite peut déclencher une fausse alarme.
- Le rythme cardiaque n'est lisible qu'au repos. Le système ne détecte ni arythmie, ni infarctus : ce n'est pas un dispositif médical.
- L'immobilité après la chute n'est pas vérifiée.
- Sans Wi-Fi, l'inférence continue mais l'alarme n'est pas transmise.
