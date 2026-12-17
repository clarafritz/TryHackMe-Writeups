### Writeup TryHackMe : Advent of Cyber 2026 - Jour 16 (Footprints in the Snow)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 16 - SSH Authentication & Log Analysis
- **Date :** 17/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le fonctionnement de l'authentification **SSH** (mot de passe vs clés cryptographiques), appréhender les attaques par force brute SSH (notamment automatisées avec **Hydra**) et apprendre à enquêter dans les journaux d'authentification Linux (`/var/log/auth.log`) pour identifier une intrusion.

#### Ce qui a été fait dans la room
- **Fondamentaux SSH & connexion à l'hôte compromis :**
  - Connexion distante via `ssh analyst@<IP>` (authentification par mot de passe) et rappel de l'option `-i` pour l'authentification par clé privée (`ssh -i id_rsa.pem user@IP`).
  - Vérification de l'identité du compte compromis avec la commande Linux `id` (lecture du `uid`).
- **Côté attaquant (SSH Brute-Force) :**
  - Compréhension du mécanisme d'une attaque par force brute sur SSH : serveur exposé, nom d'utilisateur ciblé, liste de mots de passe et automatisation.
  - Syntaxe de **Hydra** pour tester un service SSH : `hydra -l <username> -P <passwords.txt> ssh://<server_ip>`.
- **Détection & Analyse des logs Linux (`/var/log/auth.log.1`) :**
  - Repérage des motifs clés dans les journaux d'authentification :
    - `Failed password` : tentative avec un mot de passe incorrect.
    - `invalid user` : compte inexistant sur le système.
    - `Accepted password` : connexion réussie.
  - Utilisation de **`grep`** pour filtrer efficacement les échecs (`grep "Failed password" /var/log/auth.log.1`) et les réussites (`grep "Accepted password" /var/log/auth.log.1`).
  - Identification de l'adresse IP de l'attaquant, des comptes ciblés, du compte légitime réellement compromis et de l'horodatage exact de la première connexion réussie.
