### Writeup TryHackMe : Advent of Cyber 2026 - Jour 10 (Let Myself In)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 10 - SQL Injection (Authentication Bypass) & Parameterised Queries
- **Date :** 11/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le fonctionnement d'un contournement d'authentification (**Authentication Bypass**) par **injection SQL (SQLi)** sur un formulaire de connexion, exploiter le manque de filtrage des entrées utilisateur pour accéder à un tableau de bord administrateur, et identifier la remédiation par **requêtes préparées** (*parameterised queries*).

#### Ce qui a été fait dans la room
- **Analyse de la requête d'authentification :**
  - Observation de la construction dynamique de la requête SQL côté serveur (`SELECT * FROM users WHERE username = '...' AND password = '...'`).
- **Exploitation (Authentication Bypass) :**
  - Injection du payload `' OR 1=1 --` dans le champ `username` du portail *Bank of Wareville* afin de fermer la chaîne de caractères, forcer une tautologie (`1=1`) toujours vraie et commenter la vérification du mot de passe (`--`).
  - Accès direct au tableau de bord administrateur, récupération du flag et consultation des journaux laissés par les *GET Bandits*.
- **Remédiation :**
  - Comparaison entre la requête vulnérable (concaténation directe) et la requête sécurisée via **requêtes paramétrées** (*prepared statements*), qui séparent strictement le code SQL des données utilisateur.
