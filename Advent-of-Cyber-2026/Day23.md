### Writeup TryHackMe : Advent of Cyber 2026 - Jour 23 (IAM Home Alone)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 23 - AWS IAM Enumeration & Privilege Escalation
- **Date :** 28/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre l'énumération AWS IAM (utilisateurs, politiques, rôles), maîtriser le mécanisme de **Switch Role (`sts:AssumeRole`)**, lire des objets dans un bucket **S3** et invoquer une fonction **AWS Lambda** pour reprendre le contrôle du compte cloud.

#### Ce qui a été fait dans la room
- **Énumération IAM (Tâche 2) :**
  - Connexion à la console AWS avec le compte temporaire (`235240414236`).
  - Identification des **6 utilisateurs IAM** dans le compte (`IAM > Utilisateurs IAM`).
  - Inspection de la politique attachée **`TempUserPolicy`** → découverte de la permission **`sts:AssumeRole`** permettant d'endosser un premier rôle.
- **Découverte du premier rôle (Tâche 3) :**
  - Recherche du rôle **`PowerPlantAuditRole`** dans `IAM > Rôles`.
  - Vérification de ses **permissions** (`s3:ListBucket`, `s3:GetObject`) et de son onglet **Relations d'approbation (`Trust relationships`)** confirmant que notre compte temporaire est autorisé à l'assumer.
- **Switch Role & Énumération S3 (Tâche 4) :**
  - **Switch Role** (*Changer de rôle*) vers `PowerPlantAuditRole`.
  - Accès au bucket S3 `wareville-powerplant-vault-235240414236`.
  - Lecture des fichiers `password.txt` (code d'accès de la centrale) et `ops-access.txt` (nom du second rôle : **`PowerPlantOpsRole`**).
  - Second **Switch Role** vers `PowerPlantOpsRole` (disposant des droits `lambda:GetFunction`, `lambda:GetFunctionConfiguration`, `lambda:InvokeFunction`).
- **Exécution Lambda & Récupération du flag (Tâche 5) :**
  - Ouverture du service **AWS Lambda** → fonction `powerplantunlock`.
  - Premier test sans mot de passe → `ACCESS DENIED`.
  - Nouveau test avec le payload JSON `{"password": "<code_trouvé_dans_password.txt>"}` → `ACCESS GRANTED` et récupération du flag.
