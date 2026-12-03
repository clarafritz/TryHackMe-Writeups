### Writeup TryHackMe : Digital Forensics Fundamentals
-   **Parcours :** Cyber Security 101
-   **Module :** 10) Defensive Security
-   **Date :** 03/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre les principes fondamentaux de la criminalistique numérique (*Digital Forensics*), une discipline consistant à collecter, préserver et analyser scientifiquement des preuves numériques issues d'appareils électroniques afin d'élucider un incident ou un cybercrime, à travers la méthodologie standardisée du **NIST**, les règles juridiques d'acquisition de preuves, les outils d'analyse Windows et l'extraction pratique de métadonnées (`pdfinfo`, `exiftool`).

#### Notions clés
##### 1. Méthodologie NIST et domaines de la criminalistique numérique
-   **Les 4 phases du processus d'investigation (NIST) :**
  -   **Collection (Collecte) :** identifier, saisir et sécuriser les supports numériques (ordinateurs, smartphones, disques durs, clés USB) sans altérer les données originales.
  -   **Examination (Examen) :** filtrer le volume brut de données recueillies afin d'en extraire uniquement les éléments pertinents (plage horaire ciblée, compte utilisateur spécifique).
  -   **Analysis (Analyse) :** étudier et corréler les données extraites entre plusieurs sources pour reconstituer chronologiquement les faits et tirer des conclusions.
  -   **Reporting (Rapport) :** rédiger un rapport structuré présentant la méthodologie, les preuves recueillies, les conclusions techniques et des recommandations adaptées aux destinataires (justice, direction).
-   **Principaux domaines d'application :** *Computer Forensics* (postes de travail), *Disk Forensics* (supports de stockage), *Memory Forensics* (RAM), *Network Forensics* (journaux et captures réseau), *Mobile Forensics* (téléphones, SMS, GPS), *Database Forensics*, *Cloud Forensics*, *Email Forensics* (phishing) et *Malware Forensics*.

##### 2. Règles d'acquisition et préservation des preuves
-   **Autorisation légale préalable (*Proper Authorization*) :** obtention obligatoire d'un mandat (*Search Warrant*) ou d'une autorisation officielle avant toute saisie de données, garantissant la recevabilité des preuves devant un tribunal.
-   **Chaîne de possession (*Chain of Custody*) :** document officiel consignant l'intégralité de la traçabilité d'une preuve (description, identité des personnes ayant collecté ou consulté la preuve, dates/heures, lieu de stockage) afin de démontrer son authenticité et son intégrité.
-   **Bloqueurs d'écriture (*Write Blockers*) :** dispositif matériel ou logiciel intercalé entre le support saisi et la station d'analyse permettant la lecture seule et empêchant toute modification accidentelle des données ou des horodatages (*timestamps*).

##### 3. Analyse forensique Windows : images disque vs images mémoire
-   **Catégories d'images forensiques (copies bit à bit) :**
  -   **Disk Image (Image disque) :** capture des données **non volatiles** stockées sur disque dur ou SSD (fichiers, documents, historique de navigation), conservées après redémarrage.
  -   **Memory Image (Image mémoire) :** capture des données **volatiles** présentes en mémoire vive (RAM) — processus actifs, connexions réseau ouvertes, fichiers en cours d'exécution — à réaliser en priorité avant tout arrêt ou redémarrage du système.
-   **Outils Windows principaux :**
  -   **FTK Imager :** outil graphique utilisé pour créer des images disque dans différents formats et inspecter leur contenu.
  -   **Autopsy :** plateforme open source d'analyse d'images disque permettant la recherche par mots-clés, la récupération de fichiers supprimés et l'inspection des métadonnées.
  -   **DumpIt :** utilitaire en ligne de commande permettant d'acquérir rapidement une image mémoire (RAM) d'un système Windows.
  -   **Volatility :** framework open source de référence pour analyser les dumps mémoire via des plugins spécialisés (Windows, Linux, macOS, Android).

##### 4. Mise en pratique : Extraction de métadonnées (`pdfinfo` & `exiftool`)
-   **Inspection d'un document PDF (`pdfinfo`) :** exécution de `pdfinfo ransom-letter.pdf` révélant les métadonnées embarquées lors de l'export depuis Microsoft Word, notamment le nom de l'auteur (`Author`).
-   **Extraction des données EXIF d'une photo (`exiftool`) :** exécution de `exiftool` sur l'image extraite pour identifier le modèle exact de l'appareil photo (`Camera Model Name`) ainsi que les coordonnées géographiques (`GPS Position`), converties au format degrés/minutes/secondes (`° ' "`) sur une carte en ligne pour localiser la rue où le cliché a été pris.
