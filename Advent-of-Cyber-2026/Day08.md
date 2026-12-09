### Writeup TryHackMe : Advent of Cyber 2026 - Jour 8 (Behind Every Door)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 8 - Directory Brute-Forcing & Exposed Configuration Files
- **Date :** 09/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le fonctionnement des répertoires et fichiers web non référencés, utiliser l'outil **Gobuster** en ligne de commande pour mener une attaque par dictionnaire (**Directory Brute-Forcing**), et identifier un fichier de configuration exposé afin d'accéder à un panneau d'administration.

#### Ce qui a été fait dans la room
- **Énumération de répertoires cachés avec Gobuster :**
  - Lancement d'un premier scan de répertoires (`gobuster dir`) contre le site cible (*The Wareville Gazette*) à l'aide d'une wordlist.
  - Découverte d'une interface d'administration non référencée sur la page d'accueil : `/admin`.
- **Recherche de fichiers sensibles par extension (`-x`) :**
  - Exécution d'un second scan ciblant les fichiers d'environnement grâce au paramètre `-x env`.
  - Identification du fichier `config.env` laissé accessible publiquement sur le serveur web.
- **Exploitation et accès administrateur :**
  - Lecture du contenu de `config.env` permettant de récupérer les identifiants de connexion en clair.
  - Authentification réussie sur le panneau `/admin` avec les identifiants récupérés.
