### Writeup TryHackMe : SQLMap: The Basics
-   **Parcours :** Cyber Security 101
-   **Module :** 9) Offensive Security Tooling
-   **Date :** 30/11/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le mécanisme des vulnérabilités d'injection SQL (**SQL Injection / SQLi**) lors des interactions entre une application web et son système de gestion de base de données (**DBMS - Database Management System**), et maîtriser l'utilisation de l'outil automatisé **SQLMap** pour détecter et exploiter ces failles jusqu'à l'extraction complète des données (**Database Enumeration & Dumping**).

#### Notions clés
##### 1. Mécanisme de la vulnérabilité SQL Injection (SQLi)
-   **Principe :** lorsqu'une application web insère directement des entrées utilisateur (**User Input**) dans une requête **SQL (Structured Query Language)** sans validation ni assainissement (**Input Validation & Sanitization**), un attaquant peut altérer la logique de la requête exécutée par le **Database Server**.
-   **Contournement d'authentification (Authentication Bypass) :**
  -   Requête légitime : `SELECT * FROM users WHERE username = 'John' AND password = 'Un@detectable444';`
  -   Payload injecté dans le champ mot de passe : `abc' OR 1=1;-- -`
  -   **Anatomie du payload :**
    -   `'` (*Single quote*) : ferme prématurément la chaîne de caractères attendue par le backend.
    -   `OR 1=1` : introduit un opérateur booléen (**Boolean Operator**) suivi d'une tautologie toujours vraie (`1=1`), rendant l'ensemble de la clause `WHERE` vraie.
    -   `-- -` : commente la fin de la requête SQL initiale pour éviter toute erreur de syntaxe.

##### 2. Prise en main et options fondamentales de SQLMap
-   **SQLMap :** outil en ligne de commande (**CLI**) automatisant la détection et l'exploitation des failles **SQL Injection** (techniques *Boolean-based blind*, *Error-based*, *Time-based blind*, *UNION query*).
-   **Options de ciblage et de configuration :**
  -   `-u "<URL>"` : cible une URL contenant des paramètres **GET** (encadrer l'URL de guillemets simples `'...'` pour éviter l'interprétation des caractères spéciaux comme `?` ou `&` par le terminal).
  -   `-r <request_file.txt>` : analyse une requête HTTP complète (notamment **POST**) préalablement interceptée et sauvegardée dans un fichier texte.
  -   `--cookie="SESSIONID=..."` : inclut un cookie de session pour tester des points d'injection accessibles uniquement après authentification.
  -   `--level=<1-5>` : définit la profondeur et l'agressivité des tests effectués par SQLMap (ex. `--level=5` pour des scans approfondis).
  -   `--wizard` : lance l'interface interactive guidée pas à pas pour les débutants.

##### 3. Méthodologie d'énumération en entonnoir (Practical Exercise)
-   **Reconnaissance de la requête (Browser DevTools) :** inspection de l'onglet **Network** lors de la soumission du formulaire de connexion (`/ai/login`) pour identifier l'endpoint réel et ses paramètres GET (`http://<MACHINE_IP>/ai/includes/user_login?email=test&password=test`).
-   **Étape 1 — Lister les bases de données (`--dbs`) :**
    `sqlmap -u 'http://<MACHINE_IP>/ai/includes/user_login?email=test&password=test' --dbs --level=5`
-   **Étape 2 — Lister les tables d'une base cible (`-D` et `--tables`) :**
    `sqlmap -u 'http://<MACHINE_IP>/ai/includes/user_login?email=test&password=test' -D ai --tables --level=5`
-   **Étape 3 — Extraire les enregistrements d'une table (`-T` et `--dump`) :**
    `sqlmap -u 'http://<MACHINE_IP>/ai/includes/user_login?email=test&password=test' -D ai -T <table_name> --dump --level=5`
