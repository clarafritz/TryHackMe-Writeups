### Writeup TryHackMe : FlareVM: Arsenal of Tools
-   **Parcours :** Cyber Security 101
-   **Module :** 12) Defensive Security Tooling
-   **Date :** 16/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Découvrir la boîte à outils Windows **FlareVM** (*Forensics, Logic Analysis, and Reverse Engineering*) en analysant des fichiers suspects (`cryptominer.bin`, `possible_medusa.txt`, `windows.exe`, `cobaltstrike.exe`) placés dans `C:\Users\Administrator\Desktop\Sample`, à la fois sans les lancer (analyse statique) et en les exécutant (analyse dynamique).

#### Notions clés
##### 1. Les catégories d'outils dans FlareVM
-   **Rétro-ingénierie et débogage** *(comprendre le fonctionnement interne d'un programme)* : Ghidra, x64dbg, OllyDbg, Radare2, Binary Ninja, PEiD.
-   **Désassembleurs et décompilateurs** *(traduire le code machine en code lisible)* : CFF Explorer, Hopper Disassembler, RetDec.
-   **Analyse statique et dynamique** *(examiner un fichier à l'arrêt ou pendant qu'il tourne)* : Process Hacker, PEview, Dependency Walker, DIE (*Detect It Easy*).
-   **Forensique et réponse à incident** *(enquêter après une attaque)* : Volatility, Rekall, FTK Imager.
-   **Analyse réseau et fichiers** *(surveiller le trafic et lire le contenu brut)* : Wireshark, Nmap, Netcat, FileInsight, Hex Fiend, HxD.
-   **Scripts et suite Sysinternals** *(automatiser et surveiller Windows)* : Python, PowerShell Empire, Autoruns, Process Explorer (`procexp`), Process Monitor (`Procmon`).

##### 2. Analyse statique : inspecter un fichier sans l'exécuter (`PEStudio`, `CFF Explorer`, `FLOSS`)
-   **PEStudio :** affiche la carte d'identité d'un programme exécutable sans le démarrer :
  -   Les **empreintes (hashes)** : `MD5`, `SHA1`, `SHA256` et `Imphash` (empreinte basée sur les fonctions utilisées par le programme).
  -   L'**entropie** : une note sur 8 qui mesure le niveau de désordre des données ; proche de `8`, cela signifie souvent que le fichier est chiffré ou compressé pour cacher son code.
  -   Les **permissions demandées** (`manifest` → `requestedExecutionLevel`) : indique si le programme réclame les droits administrateur.
  -   Les **fonctions utilisées** (`functions`) : par exemple `set_UseShellExecute` (pour lancer d'autres programmes en cachette) ou `RijndaelManaged` et `CryptoStream` (pour chiffrer des fichiers ou des communications).
-   **CFF Explorer :** permet de calculer l'empreinte `MD5` d'un fichier pour vérifier qu'il n'a pas été modifié, et de lire sa structure interne (comme la valeur `e_magic` dans l'en-tête `DOS Header`).
-   **FLOSS :** extrait tous les textes lisibles cachés à l'intérieur d'un fichier (`FLOSS.exe .\windows.exe > windows.txt`) afin de confirmer les noms de fonctions ou adresses qu'il utilise.

##### 3. Analyse dynamique : observer un programme en action (`Process Explorer` & `Process Monitor`)
-   **Process Explorer (`procexp`) :** montre tous les programmes en cours d'exécution sous forme d'arbre (qui a lancé qui, par exemple `explorer.exe` qui lance `cobaltstrike.exe`). Un *clic droit → Properties → onglet TCP/IP* affiche les connexions réseau du programme (adresse IP contactée, port et état `SYN_SENT`).
-   **Process Monitor (`Procmon`) :** enregistre en direct tout ce que fait Windows sur les fichiers, le registre et le réseau. On utilise `Ctrl + L` pour filtrer uniquement sur `cobaltstrike.exe` (`Process Name` `contains` `cobaltstrike.exe`), et on décoche la traduction des noms réseau (`Options → Show Resolved Network Addresses` ou `Ctrl + N`) pour afficher le vrai numéro de port (`47[.]120[.]46[.]210:81`).
