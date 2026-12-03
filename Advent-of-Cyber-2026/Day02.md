### Writeup TryHackMe : Advent of Cyber 2026 - Jour 2 (Key Under the Mat)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 2 - Sécurité des mots de passe, gestionnaires et MFA
- **Date :** 03/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Identifier les faiblesses courantes à l'origine de la compromission des comptes sur *SleighTrack*, appliquer les principes de création d'un mot de passe robuste, comprendre l'intérêt des gestionnaires de mots de passe et de l'authentification multifacteurs (MFA), puis résoudre trois scénarios pratiques sur le simulateur PassSec.

#### Ce qui a été fait dans la room
- **Audit des faiblesses et vecteurs d'attaque :**
  - Identification des erreurs courantes (schémas clavier, mots du dictionnaire, informations personnelles, stockage en clair) et des techniques d'attaque associées (force brute, attaque par dictionnaire, bourrage d'identifiants).
- **Renforcement et bonnes pratiques :**
  - Construction d'une phrase secrète longue, aléatoire et unique (minimum 16 caractères), couplée à un gestionnaire de mots de passe (un seul mot de passe principal à retenir) et à la MFA.
- **Mise en pratique sur le simulateur PassSec (`Static Site`) :**
  - **The Break-In :** identification et correction d'un accès compromis par un mot de passe faible.
  - **The Stalker's Notebook :** analyse d'un scénario d'exploitation basé sur des informations personnelles / notes et sécurisation du compte.
  - **The Spare Key :** résolution d'un cas de réutilisation de mot de passe entre plusieurs services par la mise en place d'identifiants uniques.
