### Writeup TryHackMe : CyberChef: The Basics
-   **Parcours :** Cyber Security 101
-   **Module :** 12) Defensive Security Tooling
-   **Date :** 13/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le rôle de **CyberChef**, maîtriser les quatre zones de son interface, appliquer la méthodologie en quatre étapes et manipuler les opérations courantes d'extraction, de conversion temporelle et d'encodage/décodage.

#### Notions clés
##### 1. Présentation 
-   **CyberChef :** application web open-source (GCHQ) surnommée le *couteau suisse de la cybersécurité*, permettant de transformer, décoder ou chiffrer des données via des **recettes** (*recipes*).
-   **Limite :** conçu pour le traitement rapide et l'analyse ponctuelle ; pour des volumes massifs de données, d'autres outils spécialisés sont nécessaires.

##### 2. Les 4 Zones de l'Interface
-   **Operations :** catalogue d'opérations classées par catégories avec barre de recherche et aperçu au survol.
-   **Recipe :** le **cœur de l'outil**, où l'on enchaîne et paramètre les opérations dans l'ordre (`BAKE!`, `STEP`, `Auto Bake`, sauvegarde/chargement/nettoyage de recette).
-   **Input :** zone de saisie ou d'importation des données brutes (texte, fichier, dossier) avec gestion multi-onglets.
-   **Output :** affichage du résultat transformé, exportable en `.dat`, copiable ou réinjectable directement dans l'*Input* (`Replace input with output`).

##### 3. Méthodologie en 4 Étapes
1. **Définir un objectif clair :** identifier ce que l'on cherche à obtenir.
2. **Insérer les données :** coller ou charger la donnée brute dans l'*Input*.
3. **Sélectionner les opérations :** choisir et ordonner les transformations adaptées dans la *Recipe*.
4. **Vérifier le résultat :** contrôler l'*Output* et itérer depuis l'étape 1 ou 3 si nécessaire.

##### 4. Opérations Courantes
-   **Extractors :** extraction automatique d'artefacts (`Extract IP addresses`, `Extract URLs`, `Extract email addresses`).
-   **Date / Time :** conversion entre timestamp UNIX (secondes depuis le 01/01/1970 UTC) et date lisible (`From UNIX Timestamp` / `To UNIX Timestamp`).
-   **Data Format :**
  -   **Encodages en base :** `Base64` (blocs de 6 bits → index de 64 caractères), `Base85` (plus compact), `Base58` (sans caractères ambigus `I`, `l`, `0`, `O`), `Base62`.
  -   **URL Encoding :** conversion des caractères spéciaux encodés en pourcentage UTF-8 (`URL Encode` / `URL Decode`, ex. `%3A` = `:`, `%2F` = `/`).
  -   **Substitutions / Autres :** `ROT13`, `From Morse Code`, `To Hex`, `To Decimal`.
