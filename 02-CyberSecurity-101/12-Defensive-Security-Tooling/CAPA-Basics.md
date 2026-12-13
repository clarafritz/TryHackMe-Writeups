### Writeup TryHackMe : CAPA: The Basics
-   **Parcours :** Cyber Security 101
-   **Module :** 12) Defensive Security Tooling
-   **Date :** 13/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le fonctionnement de **CAPA** en analyse statique de malwares, exécuter l'outil avec ses paramètres principaux et interpréter chaque bloc de son rapport (Informations générales, MITRE ATT&CK, MAEC, MBC, Namespaces, Capabilities et CAPA Web Explorer).

#### Notions clés
##### 1. Présentation & Commandes Principales
-   **CAPA :** outil open-source d'analyse statique développé par **Mandiant FLARE**. Il analyse un binaire **sans l'exécuter** (PE, ELF, .NET, shellcode, rapports de sandbox) et applique des règles YAML pour identifier ses capacités (*capabilities*).
-   **Syntaxe & Options CLI :**
  -   `capa.exe .\fichier.bin` : exécution standard.
  -   `-h` / `--help` : afficher l'aide.
  -   `-v` / `--verbose` : rapport détaillé.
  -   `-vv` / `--vverbose` : rapport très détaillé (règles, conditions, adresses mémoire).
  -   `-j` / `--json` : sortie au format JSON (ex. `capa.exe -j -vv .\fichier.bin > resultat.json`).

##### 2. Structure du Rapport CAPA
-   **General Information :** empreintes (`md5`, `sha1`, `sha256`), mode d'analyse (`analysis`: `static`/`dynamic`), OS (`windows`), format (`pe`), architecture (`i386`, `amd64`) et chemin (`path`).
-   **MITRE ATT&CK :** associe les capacités détectées aux tactiques, techniques (`[Txxxx]`) et sous-techniques (`[Txxxx.xxx]`).
-   **MAEC (*Malware Attribute Enumeration and Characterization*) :** classe le comportement global sous `malware-category` :
  -   `Launcher` : écrit un fichier sur le disque puis l'exécute (`write and execute a file`).
  -   `Downloader` : télécharge des données depuis Internet et les écrit sur le disque (`download and write a file`).
-   **MBC (*Malware Behavior Catalogue*) :** catalogue structuré (`OBJECTIVE::Behavior::Method [Identifier]`) complétant ATT&CK, incluant des objectifs spécifiques à l'analyse (`Anti-Behavioral Analysis`, `Anti-Static Analysis`) et des micro-comportements (`PROCESS`, `MEMORY`, `DATA`, `COMMUNICATION`).

##### 3. Namespaces & Capabilities
-   **Namespace :** hiérarchie regroupant les règles par finalité (`anti-analysis`, `collection`, `communication`, `compiler`, `data-manipulation`, `executable`, `host-interaction`, `impact`, `persistence`, `linking`, `load-code`, et `nursery` pour les règles encore en maturation).
-   **Capability & Fichiers YAML :** chaque capacité correspond au nom de la règle YAML associée (en minuscules, espaces remplacés par `-`, ponctuation supprimée, ex. `check HTTP status code` → `check-http-status-code.yml`).

##### 4. CAPA Web Explorer
-   Interface web (en ligne ou hors ligne via `capa_web_explorer_offline`) permettant d'importer un export `-j -vv` (`.json`) pour inspecter interactivement les preuves (*features*, regex, appels API, adresses) et filtrer les résultats via la **Global Search Box**.
