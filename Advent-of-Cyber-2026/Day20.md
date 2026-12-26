### Writeup TryHackMe : Advent of Cyber 2026 - Jour 20 (Casing the Joint)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 20 - Reconnaissance réseau (Nmap, Banner Grabbing, UDP & Port Knocking)
- **Date :** 26/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Cartographier un serveur compromis avec **Nmap** (scans TCP par défaut, complet et de version), récupérer des bannières de services brutes avec **Netcat**, scanner un port **UDP**, et contourner un pare-feu par **port knocking** pour ouvrir un port caché et récupérer le flag final.

#### Ce qui a été fait dans la room
- **Scan TCP initial & complet (`nmap`) :**
  - Scan par défaut (top 1000 ports) : `nmap 10.128.141.5` → **4 ports TCP ouverts** (`22/ssh`, `80/http`, `3000/ppp`, `8080/http-proxy`).
  - Scan complet des 65 535 ports : `nmap -p- 10.128.141.5` → découverte du port **`1225/tcp`** à l'état **`filtered`** (protégé par un pare-feu).
- **Inspection Web (Port 80) :**
  - Lecture du code source de `http://10.128.141.5` (*View-Source* / `curl`) révélant un commentaire HTML laissé par les attaquants : un relais diffuse sur **UDP 40311**.
- **Détection de version (`-sV`) sur le port 8080 :**
  - `nmap -sV -p 8080 10.128.141.5` → identification du logiciel **`GridManager 1.6.1`** (version obsolète potentiellement vulnérable).
- **Banner Grabbing avec Netcat (Port 3000) :**
  - `nc 10.128.141.5 3000` → connexion directe au démon *Techo-Relay v3.1* qui affiche immédiatement un flag dans sa bannière.
- **Scan UDP (`-sU`) sur le port 40311 :**
  - `sudo nmap -sUVC -p 40311 10.128.141.5` → interrogation du *Grid Relay Beacon* qui révèle la séquence secrète de *port knocking* : **`24,12,2026`**.
- **Port Knocking & Flag final (Port 1225) :**
  - Exécution séquentielle et rapide des frappes avec `-Pn -n` (sans ping ni résolution DNS) :
    `nmap -Pn -n -p 24 10.128.141.5 && nmap -Pn -n -p 12 10.128.141.5 && nmap -Pn -n -p 2026 10.128.141.5`
  - Ouverture temporaire du port **`1225/tcp`** pour notre IP, puis connexion pour récupérer le flag final.
