### Writeup TryHackMe : Advent of Cyber 2026 - Jour 7 (Home (Page) Alone)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 7 - Web Fundamentals & HTTP Analysis
- **Date :** 08/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre les trois langages fondamentaux d'une page web (**HTML**, **CSS**, **JavaScript**), assimiler le mécanisme complet de résolution **DNS** et d'échange **HTTP** (requêtes, headers, méthodes, codes de statut), et analyser le code source ainsi que le trafic réseau d'un site de **Phishing** (*TBFC Holiday Gift Portal*).

#### Ce qui a été fait dans la room
- **Analyse de la structure front-end (HTML / CSS / JS) :**
  - Inspection du code source de la page frauduleuse (`https://tbfc-holiday-2026.thm/confirm`) déployée par les attaquants (**GET Bandits** : *Echo* et *Techno*).
  - Identification de la structure **HTML** (`<form method="POST" action="/submit">`) conçue pour exfiltrer des informations internes sensibles (outils utilisés, solutions de sécurité, identifiants).
  - Repérage des règles de mise en forme **CSS** (`background: #fdf6e3`) et compréhension du rôle de **JavaScript** pour le dynamisme des applications web modernes.
- **Analyse du cycle de vie d'une requête Web (DNS & HTTP) :**
  - Traçage de la résolution **DNS** traduisant le domaine malveillant `tbfc-holiday-2026.thm` vers l'adresse IP `10.10.87.42`.
  - Inspection des requêtes et réponses **HTTP** : méthode `GET /confirm HTTP/1.1` pour charger le piège, méthode `POST` lors de la soumission du formulaire, analyse des en-têtes (**Headers** comme `Host` et `User-Agent: Mozilla/5.0`) et vérification du **Status Code** `200 OK`.
