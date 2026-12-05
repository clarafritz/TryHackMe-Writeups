### Writeup TryHackMe : Advent of Cyber 2026 - Jour 4 (/home Alone)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 4 - Linux Fundamentals (CLI Basics)
- **Date :** 05/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Prendre en main les commandes de base du terminal Linux (**CLI**) sur une machine oubliée (`ECTO1-WEB`) afin de s'orienter dans le **File System**, vérifier les informations système et les ressources matérielles, inspecter un service actif et analyser le code source d'un script Bash pour extraire le flag.

#### Ce qui a été fait dans la room
- **Orientation et identification sur la machine (`mcskidy@ECTO1-WEB`) :**
  - Vérification du répertoire courant (`pwd` $\rightarrow$ `/home/mcskidy`), de l'identité utilisateur (`whoami`), du nom de la machine (`hostname`) et de la durée de fonctionnement (`uptime -p`).
  - Affichage du contenu du répertoire personnel (`ls`) et lecture du journal de développement (`cat notes.txt`).
- **Audit rapide de l'état du système (System Check) :**
  - Vérification de la distribution Linux installée (`lsb_release -a` $\rightarrow$ Ubuntu 24.04.4 LTS), de l'utilisation de la mémoire RAM (`free -h`) et de l'espace disque disponible (`df -h`), ainsi que du statut des services en arrière-plan (`systemctl status`).
- **Exploration du répertoire web et analyse du script Bash :**
  - Navigation vers le dossier du serveur web (`cd /var/www/ecto1`) et listage des fichiers présents (`call-ecto1.sh`, `index.html`, `quotes.txt`).
  - Lecture du script Bash via un **Pipe** (`cat call-ecto1.sh | less`) pour analyser sa logique de traitement des entrées et récupérer le flag codé en dur dans la condition `Flag trigger`.
