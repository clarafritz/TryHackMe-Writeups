### Writeup TryHackMe : Advent of Cyber 2026 - Jour 9 (Next Door Neighbour)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 9 - IDOR (Insecure Direct Object Reference) & Broken Access Control
- **Date :** 10/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le mécanisme d'une vulnérabilité **IDOR** (*Insecure Direct Object Reference*), distinguer l'**authentification** de l'**autorisation** côté serveur, exploiter un paramètre d'URL non contrôlé pour accéder aux données d'un autre utilisateur, et identifier les bonnes pratiques de remédiation.

#### Ce qui a été fait dans la room
- **Identification de la référence directe dans l'URL :**
  - Connexion au portail abonné de *The Wareville Gazette* avec un compte légitime (`user_id=54`).
  - Observation de l'exposition directe de l'identifiant utilisateur en paramètre GET : `/account.php?user_id=54`.
- **Exploitation de l'IDOR et énumération :**
  - Modification manuelle du paramètre `user_id` dans la barre d'adresse vers `user_id=1` (premier compte créé, appartenant au responsable sécurité).
  - Accès non autorisé aux informations personnelles et aux notes privées du compte, permettant de récupérer le flag.
- **Analyse des remédiations :**
  - Constat que l'encodage en Base64 (`NTQ=`) ou l'usage d'identifiants aléatoires (UUID) ne remplacent pas un contrôle d'accès côté serveur vérifiant l'appartenance de la ressource à la session active.
