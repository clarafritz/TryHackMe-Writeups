### Writeup TryHackMe : Advent of Cyber 2026 - Jour 19 (Battle Plan)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 19 - Red Team Foundation (Scope, Méthodologie & Preuve sans dommage)
- **Date :** 24/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre ce qui distingue un test d'intrusion autorisé d'une cyberattaque : travailler dans un **périmètre signé (*scope*)**, suivre une **méthode structurée** basée sur des preuves (*evidence*), démontrer un risque de manière **réversible et proportionnée**, et rédiger un rapport factuel.

#### Ce qui a été fait dans la room
- **Le mandat signé (*The Signed Brief*) :**
  - Analyse des 3 éléments clés définis avec **Wareville Council** avant toute action : le **goal** (tester si un compte approuvé peut interrompre le *Grid Training Controller*), le **scope** (*in-scope* : `GRID-TRAIN-01`, portail d'entraînement, compte `test-grid-operator`, `TBFC-LAPTOP-07`, écouteur `10.10.24.19` ; *out-of-scope* : `WAREVILLE-GRID-PROD` et services en prod), et la **stop condition** (preuve enregistrée et *heartbeat* restauré en < 60 s).
- **La méthode en 6 étapes (*The Attacker's Method*) :**
  - *1. Confirm permission* → *2. Define the goal* → *3. Gather information* (*reconnaissance*) → *4. Build and test a path* → *5. Prove impact safely* → *6. Restore, stop and report*.
- **Construction et test du chemin (*Build the Attack Path*) :**
  - **Reconnaissance :** lecture du diagramme et du portail fournis sans scanner tout le réseau.
  - **Accès & test :** utilisation du compte autorisé `test-grid-operator` depuis `TBFC-LAPTOP-07` pour atteindre `GRID-TRAIN-01`, puis envoi de 3 signaux de test inoffensifs vers `10.10.24.19`.
- **Preuve sans dommage (*Prove the Risk, Then Stop*) :**
  - Application des deux critères d'une preuve sûre : **réversible** et **proportionnée**.
  - Mise en pause du signal *heartbeat* simulé (< 60 s) pour prouver l'impact, puis restauration immédiate et arrêt du test.
- **Rapport factuel & respect du scope (*Report What the Evidence Shows*) :**
  - Structure d'un constat en 5 parties : **Finding** (faiblesse), **Evidence** (preuve directe), **Impact** (risque), **Recommendation** (correctif) et **Limitation** (ce qui n'a pas été testé).
  - Refus et blocage de la cible hors périmètre ajoutée par Techo (`WAREVILLE-GRID-PROD` — **OUT OF SCOPE**).
