### Writeup TryHackMe : Advent of Cyber 2026 - Jour 21 (Top of the Stairs)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 21 - Linux Privilege Escalation (SUID, Énumération & CVE-2025-32463 sur sudo)
- **Date :** 27/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre la différence entre un accès initial (*foothold*) et le contrôle total (`root`), distinguer l'élévation de privilèges **verticale** et **horizontale**, comprendre le mécanisme **SUID**, puis énumérer et exploiter une faille sur un outil de confiance (`sudo` — **CVE-2025-32463**) pour obtenir un shell `root` et lire le flag.

#### Ce qui a été fait dans la room
- **Concepts de Privilege Escalation :**
  - Distinction entre élévation **verticale** (monter vers `root`, `UID 0`) et **horizontale** (passer à un autre compte de même niveau).
  - Mécanisme du bit **SUID** (`s` à la place de `x` dans `ls -l`, ex. `-rwsr-xr-x` sur `/usr/bin/passwd`) : le binaire s'exécute avec les privilèges de son propriétaire (`root`).
  - Rappel des failles sur outils système de confiance : *PwnKit* (`CVE-2021-4034` sur `pkexec`) et *Baron Samedit* (`CVE-2021-3156` sur `sudo`).
- **Énumération (`bandit-hunter@techo-relay`) :**
  - Connexion SSH avec le compte bas privilège `bandit-hunter` (`CatchMeIfYouCan`).
  - `id` → `uid=1001(bandit-hunter)`, aucun groupe privilégié.
  - `sudo --version` → **`Sudo version 1.9.15p5`** (vulnérable à **`CVE-2025-32463`**, qui affecte les versions `1.9.14` à `1.9.17`).
  - `sudo -l` → refusé (aucun droit sudoers requis pour l'exploitation).
- **Analyse & Exploitation (`CVE-2025-32463`) :**
  - `sudo` résout les chemins dans un faux répertoire racine spécifié via l'option **`--chroot`** (`-R`) *avant* de vérifier la politique `sudoers`.
  - L'exploit (`exploit.sh` + `library.c`) crée un faux root contenant un fichier **`nsswitch.conf`** malveillant pointant vers une bibliothèque partagée compilée par l'attaquant (fonction *constructor* appelant `setreuid(0,0)` / `setregid(0,0)` et lançant `/bin/bash`).
  - Exécution de `./exploit.sh` → obtention d'un shell **`root@techo-relay:/#`**.
- **Vérification & Défense :**
  - `id` → `uid=0(root) gid=0(root)`.
  - Lecture du flag final : `cat /root/flag.txt`.
  - Correctif : mise à jour vers **`sudo 1.9.17p1`** et application du principe du moindre privilège.
