### Writeup TryHackMe : Security Principles
-   **Parcours :** Cyber Security 101
-   **Module :** 13) Build Your Cyber Security Career
-   **Date :** 17/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre les bases de la cybersécurité : la triade CIA et son opposé DAD, l'Hexade de Parker, les grands modèles de sécurité, les principes de défense, la norme ISO/IEC 19249, la différence entre vulnérabilité/menace/risque, et le modèle de responsabilité partagée dans le cloud.

#### Notions clés
##### 1. Les 5 termes de base
-   **Asset *(Actif)* :** tout ce qui a de la valeur et qu'on veut protéger (données, appareils, services).
-   **Vulnerability *(Vulnérabilité)* :** une faiblesse qu'un attaquant peut exploiter.
-   **Threat *(Menace)* :** un danger potentiel capable d'exploiter une vulnérabilité.
-   **Risk *(Risque)* :** la probabilité qu'une menace exploite une vulnérabilité, combinée à l'impact (les dégâts) pour l'entreprise.
-   **Security control *(Contrôle de sécurité)* :** toute mesure qui réduit le risque (cadenas, mot de passe, pare-feu).

##### 2. La triade CIA et son opposé DAD
-   **Confidentiality *(Confidentialité)*** ↔ **Disclosure *(Divulgation)* :** seules les personnes autorisées accèdent aux données (vs fuite ou exposition).
-   **Integrity *(Intégrité)*** ↔ **Alteration *(Altération)* :** les données ne sont pas modifiées sans autorisation (vs modification malveillante ou accidentelle).
-   **Availability *(Disponibilité)*** ↔ **Destruction / Denial *(Destruction / Déni)* :** le service reste accessible quand on en a besoin (vs panne ou destruction).
-   **Au-delà de CIA :** **Authenticity** (prouver la vraie origine d'une donnée) et **Nonrepudiation** (empêcher quelqu'un de nier être à l'origine d'une action).
-   **Hexade de Parker *(1998)* :** ajoute **Utility** (les données doivent rester utilisables, ex. ne pas perdre la clé de déchiffrement) et **Possession** (éviter le vol ou la perte de contrôle, ex. vol de disque dur ou ransomware).

##### 3. Les 3 modèles de sécurité
-   **Bell-LaPadula *(Confidentialité)* :** *No read up, no write down* (forme courte : *write up, read down*).
-   **Biba *(Intégrité)* :** *No read down, no write up* (forme courte : *read up, write down*).
-   **Clark-Wilson *(Intégrité)* :** les données protégées (**CDI**) ne sont modifiées que par des procédures approuvées (**TPs**) et vérifiées par des contrôles (**IVPs**).

##### 4. Défense en profondeur & Confiance
-   **Defence-in-Depth *(Sécurité multi-niveaux)* :** empiler plusieurs couches de protection pour bloquer la majorité des attaques et ralentir les autres.
-   **Trust but Verify *(Faites confiance, mais vérifiez)* :** accorder l'accès mais surveiller les actions via les logs (proxy, IDS/IPS).
-   **Zero Trust *(Confiance zéro)* :** ne faire confiance à personne par défaut, exiger authentification et autorisation à chaque accès. Repose souvent sur la **microsegmentation** (découper le réseau en tout petits segments isolés).

##### 5. Norme ISO/IEC 19249
-   **5 principes d'architecture :** *Domain Separation* (séparation de domaine), *Layering* (mise en couches), *Encapsulation* (cacher l'interne via des méthodes/API), *Redundancy* (doubler le matériel critique, ex. RAID 5), *Virtualization* (isoler les systèmes).
-   **5 principes de conception (*design*) :**
    1. *Least Privilege* (moindre privilège).
    2. *Attack Surface Minimisation* (réduire la surface d'attaque en coupant ce qui est inutile).
    3. *Centralized Parameter Validation* (valider les entrées utilisateur à un seul endroit).
    4. *Centralized General Security Services* (centraliser l'authentification, ex. Active Directory).
    5. *Preparing for Error and Exception Handling* (prévoir les pannes pour échouer en sécurité, *fail safe*).

##### 6. Responsabilité partagée dans le Cloud
-   **IaaS *(ex. Amazon EC2)* :** le fournisseur gère le physique et la virtualisation ; tu gères l'OS, les applications et les données.
-   **PaaS *(ex. Azure App Service)* :** le fournisseur gère en plus l'OS et l'environnement d'exécution ; tu gères le code, les réglages et les données.
-   **SaaS *(ex. Microsoft 365)* :** le fournisseur gère toute l'application ; tu gères tes comptes, tes accès et tes données.
