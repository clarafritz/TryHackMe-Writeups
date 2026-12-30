### Writeup TryHackMe : OWASP Top 10 2025: IAAA Failures
- **Parcours :** Cyber Security 101
- **Module :** 14) OWASP Top 10 (2025)
- **Date :** 30/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre les 4 piliers du modèle **IAAA** et les 3 catégories de l'OWASP Top 10 2025 associées à ses défaillances (`A01`, `A07`, `A09`), puis les mettre en pratique sur des laboratoires interactifs.

#### Notions clés
##### 1. Modèle IAAA
Ordre strict de vérification (impossible de sauter une étape) :
- **Identity** (Identité) : compte unique représentant un utilisateur ou un service.
- **Authentication** (Authentification) : preuve d'identité (mot de passe, OTP, *passkeys*).
- **Authorisation** (Autorisation) : droits accordés à cette identité.
- **Accountability** (Traçabilité / Responsabilité) : enregistrer et alerter sur *qui* a fait *quoi*, *quand* et *d'où*.

##### 2. A01 : Broken Access Control (Contrôle d'accès défaillant)
- Le serveur ne vérifie pas correctement **qui a accès à quoi** à chaque requête.
- **IDOR *(Insecure Direct Object Reference)*** : modifier un identifiant dans l'URL (ex. `?id=7` → `?id=6`) pour accéder aux données d'un autre compte.
- **Élévation de privilèges :** *horizontale* (même rôle, données d'un autre utilisateur) ou *verticale* (gain de droits vers un rôle supérieur, ex. admin).
- **Défense :** vérifications d'autorisation côté serveur à chaque requête, identifiants imprévisibles/indirects et journalisation des accès sensibles.

##### 3. A07 : Authentication Failures (Défaillances d'authentification)
- Incapacité à vérifier ou lier de manière fiable l'identité d'un utilisateur (énumération de comptes, mots de passe faibles, failles logiques comme la sensibilité à la casse `aDmin` vs `admin`, gestion non sécurisée des sessions/cookies).
- **Défense :** index uniques sur la forme canonique (insensible à la casse), limitation de débit (*rate limiting*) / blocage contre le *brute-force*, rotation des sessions lors des changements de mot de passe ou de privilèges.

##### 4. A09 : Logging & Alerting Failures (Défaillances de journalisation et d'alerte)
- Absence de traces ou d'alertes empêchant de détecter et d'enquêter sur une attaque (ex. rafale `401 Unauthorized` suivie d'un `200 OK` sur un endpoint sensible).
- **Défense :** journaliser tout le cycle de vie de l'authentification (succès/échecs, changements de MDP/2FA/rôle, actions admin), centraliser les logs hors hôte avec rétention et configurer des alertes sur les anomalies.
