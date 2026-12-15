### Writeup TryHackMe : Advent of Cyber 2026 - Jour 14 (The Pickpocket)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 14 - Malware, Info Stealers & Password Security
- **Date :** 15/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre ce qu'est un **malware** (*malicious software*), identifier les principales familles de malwares et démystifier les idées reçues autour de leur fonctionnement, analyser le mécanisme d'un **info stealer** ciblant les mots de passe enregistrés dans les navigateurs web, et mettre en pratique les habitudes défensives permettant de bloquer ce type d'attaque.

#### Ce qui a été fait dans la room
- **Fondamentaux sur les Malwares :**
  - Distinction entre les grandes familles : **Virus** (se cache dans un fichier/programme et se propage à l'exécution), **Worm** (se propage seul sur le réseau sans clic), **Trojan** (se déguise en logiciel légitime), **Ransomware** (chiffre/bloque les fichiers contre rançon), **Spyware / Info Stealer** (vole discrètement les données) et **Adware** (publicités intrusives).
  - Vecteurs d'infection courants des info stealers : logiciels piratés/crackés présentés comme « gratuits », faux installeurs, liens sponsorisés frauduleux et pièces jointes malveillantes.
- **Analyse du fonctionnement d'un Info Stealer (Simulation pratique) :**
  - Compréhension de la faille du stockage navigateur : bien que les mots de passe soient chiffrés sur le disque, la clé de déchiffrement réside sur la **même machine** (*computer*), permettant à tout programme s'exécutant sous la session de l'utilisateur de les déchiffrer instantanément.
  - Exécution de l'outil d'analyse `./peek-passwords.sh` dans `~/recovered-tool` pour observer l'extraction en clair des identifiants enregistrés dans le navigateur et récupération du flag.
- **Validation des contre-mesures défensives :**
  - Test de `./peek-passwords.sh --target vault` sur le coffre-fort d'un **gestionnaire de mots de passe** (*Password Manager*) : l'outil ne récupère rien (*nothing*), car la clé maître (*master password*) n'est pas stockée en clair sur la machine.
  - Combinaison des 3 réflexes clés : **Password Manager** (coffre chiffré avec mot de passe maître + mots de passe uniques), **MFA / Two-Step Verification** (second facteur d'authentification) et **téléchargements depuis des sources officielles uniquement**.
