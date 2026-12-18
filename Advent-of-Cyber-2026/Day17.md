### Writeup TryHackMe : Advent of Cyber 2026 - Jour 17 (Unwrap the Evidence)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 17 - Digital Forensics (File Repair, Metadata & Hidden Data)
- **Date :** 18/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre comment un système identifie réellement un fichier (les **magic bytes** / signatures hexadécimales), réparer un fichier corrompu à la main avec un éditeur hexadécimal, extraire les métadonnées **EXIF** (date et coordonnées GPS) et découvrir/extraire des données cachées (stéganographie par concaténation).

#### Ce qui a été fait dans la room
- **Identification & Réparation de fichier corrompu (`grid_dump`) :**
  - Vérification initiale avec `file grid_dump` → identifié comme `data` à cause des premiers octets effacés.
  - Inspection des octets bruts avec `xxd grid_dump | head -2` : découverte des marqueurs lisibles **`JFIF`** et **`Exif`** confirmant qu'il s'agit d'une image **JPEG**.
  - Réparation de l'en-tête avec **`hexedit grid_dump`** : restauration de la signature hexadécimale complète **`FF D8 FF`** à la place des octets `00 00 00`, puis sauvegarde (`Ctrl + X`, `Y`).
  - Renommage en `grid_dump.jpg` et ouverture de l'image pour identifier le nom de code de l'opération des *GET Bandits*.
- **Analyse des métadonnées EXIF (`exiftool`) :**
  - Extraction de toutes les métadonnées avec `exiftool grid_dump.jpg` (notamment `Date/Time Original`).
  - Conversion des coordonnées GPS au format décimal avec `exiftool -c "%.6f" -GPSPosition grid_dump.jpg` (en appliquant le signe `-` pour l'Ouest/Sud) afin de localiser la ville exacte sur une carte.
- **Découverte & Extraction de données cachées :**
  - Recherche de texte lisible dans les octets bruts avec **`strings`** → découverte du mot de passe caché (`GETBandits note: vault key is bl4ck0ut`) et du nom de fichier `orders.txt`.
  - Analyse des fichiers imbriqués avec **`binwalk grid_dump.jpg`** → confirmation de la présence d'une **archive ZIP** cachée à la fin de l'image JPEG.
  - Extraction de l'archive protégée par mot de passe avec **`unzip -P <mot_de_passe> grid_dump.jpg`** et lecture de la note récupérée (`orders.txt`) pour identifier l'adresse IP du serveur de contrôle et l'élément à désactiver pour rétablir le courant.
