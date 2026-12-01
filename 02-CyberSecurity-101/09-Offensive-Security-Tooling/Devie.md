### Writeup TryHackMe : Devie

* **Parcours :** Cyber Security 101
* **Module :** 09) Offensive Security Tooling
* **Date :** 01/12/2026
* **Niveau :** Medium

---

#### Objectifs de la Room

* Exploiter une vulnérabilité d'exécution de code arbitraire sur une application web Python/Flask afin d'obtenir un premier accès (*Initial Access*) en tant que `bruce`.
* Effectuer une élévation de privilèges horizontale vers l'utilisateur `gordon` en exploitant un droit `sudo` et une attaque par texte clair choisi (*Chosen-Plaintext Attack*) sur un chiffrement XOR.
* Réaliser une élévation de privilèges verticale vers `root` en détournant une tâche planifiée (*Cron Job*) via une injection de joker (*Wildcard Injection*) sur la commande `cp`.

---

#### Notions clés et Méthodologie

##### 1. Reconnaissance et Initial Access (Server-Side Code Injection)
* **Analyse de surface :** Le scan de ports révèle un service SSH (`22`) et une application web HTTP (`5000`) développée sous Python/Flask proposant une calculatrice mathématique.
* **Inspection du code source :** Le téléchargement du code source de l'application (`app.py`) met en évidence l'utilisation directe de la fonction Python `eval()` sur les entrées utilisateur sans filtrage préalable.
* **Exploitation :** L'injection d'une charge utile Python dans le paramètre vulnérable permet d'exécuter des commandes système côté serveur et d'obtenir un *Reverse Shell* sous l'utilisateur `bruce` (`flag1.txt`).

##### 2. Mouvement latéral : Chosen-Plaintext Attack sur XOR (`bruce` vers `gordon`)
* **Énumération locale (`sudo -l`) :** L'utilisateur `bruce` est autorisé à exécuter le script `/opt/encrypt.py` avec les privilèges de `gordon` sans mot de passe.
* **Analyse cryptographique :** Le script applique un chiffrement XOR à clé répétée (`key = "supersecretkeyxorxor"`) suivi d'un encodage Base64. Un fichier `note` dans le répertoire de `bruce` contient le mot de passe chiffré de `gordon`.
* **Exploitation :** Grâce à la réversibilité de l'opération XOR ($A \oplus B \oplus A = B$), soumettre une chaîne connue (ex. `"AAAAAAAAAAAAAAAAAAAA"`) au script permet d'extraire la clé secrète par comparaison bit à bit, puis de déchiffrer le mot de passe de `gordon` (`G0th@mR0ckz!`) et d'accéder à `flag2.txt`.

##### 3. Privilege Escalation : Wildcard Injection sur `cp` (`gordon` vers `root`)
* **Identification de la tâche automatisée :** Le répertoire `/home/gordon/backups/` est mis à jour chaque minute par l'utilisateur `root`. L'inspection du script `/usr/bin/backup` révèle qu'il se déplace dans `/home/gordon/reports/` (où `gordon` possède les droits d'écriture) et exécute `cp * /home/gordon/backups/`.
* **Mécanisme de la vulnérabilité :** Le caractère joker (`*`) est interprété par le shell avant l'exécution de `cp`. Si un nom de fichier commence par `--`, la commande `cp` le traite comme un argument en ligne de commande plutôt que comme un fichier.
* **Exploitation :**
  * Copie du binaire `/bin/bash` dans `~/reports/bash` avec activation du bit SUID (`chmod +s ./bash`).
  * Création d'un fichier vide nommé `--preserve=mode` (`touch -- "--preserve=mode"`).
  * Lors de l'exécution du script par `root`, `cp` interprète `--preserve=mode` comme une option et conserve les permissions SUID sur la copie `/home/gordon/backups/bash`.
  * L'exécution de `~/backups/bash -p` permet d'obtenir un shell avec les privilèges `root` et de lire le drapeau final.

##### 4. Bonnes pratiques de remédiation
* **Validation des entrées :** Ne jamais passer d'entrées utilisateur directement dans des fonctions d'évaluation dynamique comme `eval()`.
* **Cryptographie :** Ne jamais concevoir d'algorithme de chiffrement maison (XOR à clé statique) ; utiliser des standards éprouvés (AES-GCM, Argon2id pour les mots de passe).
* **Sécurisation des scripts automatisés :** Éviter les jokers non protégés (`*`) dans les scripts exécutés avec des privilèges élevés ou utiliser le séparateur d'options `--` (ex. `cp -- ./* /destination/`).
