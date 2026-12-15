### Writeup TryHackMe : REMnux: Getting Started
-   **Parcours :** Cyber Security 101
-   **Module :** 12) Defensive Security Tooling
-   **Date :** 15/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Prendre en main l'environnement d'analyse de malwares **REMnux VM** à travers trois cas pratiques : l'analyse statique de documents Office avec **oledump.py** et **CyberChef**, la simulation de services réseau avec **INetSim**, et le prétraitement d'images mémoire avec **Volatility 3** et **strings**.

#### Notions clés
##### 1. Analyse Statique de Documents (`oledump.py` & CyberChef)
-   **`oledump.py` :** outil Python permettant d'inspecter les flux de données (*data streams*) des fichiers OLE2 (documents Microsoft Office).
  -   `oledump.py <fichier>` : lister les flux (`A1`, `A2`…). La lettre **`M`** indique la présence d'une macro VBA.
  -   `oledump.py <fichier> -s <numéro> --vbadecompress` : sélectionner (`-s`) et décompresser le code VBA d'une macro.
-   **Désobfuscation & Payload :** nettoyage des caractères parasites avec **CyberChef** (*Find/Replace*) révélant une commande PowerShell (`-WindowStyle hidden -executionpolicy bypass`) utilisant `Invoke-WebRequest` (`-Uri`, `-OutFile`) et `Start-Process` pour télécharger et exécuter un binaire depuis `$TempFile`.

##### 2. Simulation Réseau (`INetSim`)
-   **Configuration :** éditer `/etc/inetsim/inetsim.conf` pour définir `dns_default_ip` sur l'IP de la VM REMnux, puis démarrer avec `sudo inetsim`.
-   **Capture & Rapport :** intercepte les requêtes HTTP/HTTPS/DNS (retourne des fichiers factices depuis `/var/lib/inetsim/http/fakefiles/`) et génère un journal détaillé à l'arrêt (`Ctrl + C`) dans `/var/log/inetsim/report/report.<PID>.txt`.

##### 3. Prétraitement d'Images Mémoire (`Volatility 3` & `strings`)
-   **`vol3 -f <image.mem> <plugin>` :** extraction d'artefacts Windows :
  -   `windows.pstree.PsTree` : arborescence des processus par PPID.
  -   `windows.pslist.PsList` / `windows.psscan.PsScan` : processus actifs ou cachés/terminés.
  -   `windows.cmdline.CmdLine` : arguments de lancement.
  -   `windows.filescan.FileScan` / `windows.dlllist.DllList` : fichiers en mémoire et DLL/chemins des binaires chargés.
  -   `windows.malfind.Malfind` : détection de zones mémoire suspectes (code injecté).
-   **Extraction de chaînes (`strings`) :**
  -   `strings <dump> > ascii.txt` (ASCII)
  -   `strings -e l <dump> > little_endian.txt` (Unicode 16-bit Little-Endian)
  -   `strings -e b <dump> > big_endian.txt` (Unicode 16-bit Big-Endian)
