### Writeup TryHackMe : Advent of Cyber 2026 - Jour 12 (Last Cookie Standing)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 12 - Race Conditions & Concurrent Web Requests
- **Date :** 13/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre comment survient une **condition de concurrence** (*race condition*) lorsque plusieurs requêtes simultanées accèdent et modifient le même état côté serveur avant sa mise à jour, identifier la requête sensible d'émission de jetons sur le *Wareville Incident Review Portal*, et exploiter la faille en Python pour générer plusieurs jetons valides à partir d'un seul rapport.

#### Ce qui a été fait dans la room
- **Analyse du comportement séquentiel :**
  - Observation du portail web (`http://10.129.169.4/`) où le classificateur IA recommande l'émission d'un jeton d'investigation pour le rapport n° 12.
  - Identification de l'endpoint sensible (`POST /api/reports/12/issue-token`) et vérification qu'un double clic manuel rejette bien la seconde demande lorsque les requêtes sont traitées l'une après l'autre.
- **Exploitation (Race Condition) :**
  - Réinitialisation du laboratoire (*Reset Lab*) puis exécution depuis l'AttackBox d'un script Python (`concurrent.futures.ThreadPoolExecutor`) envoyant 10 requêtes `POST` simultanées vers `/api/reports/12/issue-token`.
  - Contournement de la règle métier (*un rapport = un jeton*) grâce au décalage temporel (*timing*) entre la vérification initiale et l'enregistrement de l'état en base, générant plusieurs jetons valides dans le tableau **Token History** et révélant le flag.
- **Remédiation :**
  - Mise en place d'opérations atomiques et d'un verrouillage en base de données (*database locking*) pour traiter les demandes de manière séquentielle, ajout de contraintes d'unicité (`UNIQUE`) et utilisation de clés d'idempotence (*idempotency controls*).
