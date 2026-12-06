### Writeup TryHackMe : Advent of Cyber 2026 - Jour 5 (Open House)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 5 - OSINT (Open Source Intelligence)
- **Date :** 06/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le fonctionnement d'une collecte d'informations en sources ouvertes (**OSINT**) utilisée pour préparer une attaque de **Phishing** ciblée, découvrir des pages web non référencées via le fichier `robots.txt`, extraire les **Metadata** cachées d'un fichier PDF et corréler un nom d'utilisateur avec une identité réelle.

#### Ce qui a été fait dans la room
- **Reconnaissance web passive sur *The Wareville Gazette* :**
  - Consultation de l'annuaire public (*Our Team*) afin d'identifier les employés, leurs fonctions et la convention de nommage des adresses e-mail (`firstname.lastname@gazette.thm`).
- **Découverte de ressources non liées via `robots.txt` :**
  - Lecture du fichier `/robots.txt` à la racine du site et exploitation de la directive `Disallow:` pour accéder à la page d'archives interne non référencée (`/archive`).
- **Extraction des Metadata et corrélation d'identité :**
  - Téléchargement du rapport annuel au format PDF (`WarevilleGazetteAnnualReport2025.pdf`) et analyse avec `exiftool` afin d'extraire le nom d'utilisateur présent dans le champ `Author` (`jfrostwood`).
  - Association de ce pseudonyme au profil correspondant sur la page d'archives (*Jamie Frostwood*) afin de reconstituer un dossier complet exploitable en **Social Engineering**.
