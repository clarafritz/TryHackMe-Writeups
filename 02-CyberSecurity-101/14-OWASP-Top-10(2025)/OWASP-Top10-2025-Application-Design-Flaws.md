### Writeup TryHackMe : OWASP Top 10 2025: Application Design Flaws
- **Parcours :** Cyber Security 101
- **Module :** 14) OWASP Top 10 (2025)
- **Date :** 31/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre les 4 catégories de l'OWASP Top 10 2025 liées aux défauts d'architecture et de conception logicielle (`AS02`, `AS03`, `AS04`, `AS06`), puis les mettre en pratique sur des laboratoires interactifs.

#### Notions clés
##### 1. AS02 : Security Misconfigurations (Mauvaises configurations de sécurité)
- Erreurs dans la configuration de l'environnement, du serveur ou du réseau (paramètres par défaut faibles, services ou buckets cloud exposés, absence de contrôle d'accès API, messages d'erreur verbeux exposant des *stack traces*).
- **Lab :** sur `/api/user/<user_id>`, remplacer l'identifiant numérique par du texte déclenche une exception Python (`ValueError`) renvoyant la *stack trace* complète et le flag.
- **Défense :** durcir (*harden*) les configurations par défaut, appliquer le moindre privilège, masquer les *stack traces* en production et auditer régulièrement les permissions cloud/IA.

##### 2. AS03 : Software Supply Chain Failures (Défaillances de la chaîne d'approvisionnement)
- Utilisation de composants, librairies, dépendances, pipelines CI/CD ou modèles d'IA tiers compromis, obsolètes ou non vérifiés (ex. *SolarWinds Orion* en 2021).
- **Lab :** application utilisant une ancienne dépendance vulnérable importée (`lib/vulnerable_utils.py`).
- **Défense :** vérifier les composants tiers, surveiller/patcher régulièrement, verrouiller les pipelines CI/CD, suivre la provenance des dépendances (*SBOM*) et intégrer la modélisation des menaces au *SDLC*.

##### 3. AS04 : Cryptographic Failures (Défaillances cryptographiques)
- Chiffrement absent ou mal implémenté (algorithmes faibles comme `MD5`, `SHA-1`, mode `ECB`, secrets codés en dur, certificats TLS invalides, absence de rotation des clés).
- **Lab :** clé secrète codée en dur (`SECRET_KEY` en `ECB`) exposée en clair dans le fichier JavaScript côté client (`static/js/decrypt.js`).
- **Défense :** algorithmes modernes (`AES-GCM`, `ChaCha20-Poly1305`), `TLS 1.3`, services de gestion de clés (*Azure Key Vault*, *AWS KMS*, *HashiCorp Vault*) et rotation régulière des secrets.

##### 4. AS06 : Insecure Design (Conception non sécurisée)
- Défaut de logique ou d'architecture intégré dès la conception (absence de *threat modeling*, hypothèses erronées sur le comportement utilisateur/IA, ex. *Clubhouse*). Ne se corrige pas par un simple *patch*.
- **Lab :** restriction d'accès reposant sur l'hypothèse que seuls les appareils mobiles accèdent au service (contournable en modifiant les en-têtes HTTP / *User-Agent*).
- **Défense :** modélisation des menaces continue (y compris pour l'IA), exigences de sécurité claires avant le développement, contrôles métier côté serveur
