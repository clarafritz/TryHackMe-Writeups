### Writeup TryHackMe : Incident Response Fundamentals
-   **Parcours :** Cyber Security 101
-   **Module :** 10) Defensive Security
-   **Date :** 04/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Maîtriser le cycle de vie de l'**Incident Response (IR)** : qualification des **Alerts** (*False Positive* vs *True Positive*), évaluation de la **Severity**, application des frameworks **SANS (PICERL)** et **NIST**, utilisation des outils de détection/remédiation (**SIEM**, **AV**, **EDR**) et des **Playbooks** / **Runbooks**, avec mise en pratique sur un scénario de *Phishing*.

#### Notions clés
##### 1. Qualification des Alerts & Severity
-   **Workflow :** *Event* (action dans les logs) $\rightarrow$ *Alert* (activité suspecte détectée) $\rightarrow$ *Incident* (alerte confirmée).
-   **Triage :**
  -   **False Positive :** activité légitime déclenchant une alerte à tort.
  -   **True Positive :** menace réelle confirmée, requalifiée en **Incident**.
-   **Severity :** priorisation par impact potentiel (*Low*, *Medium*, *High*, *Critical*).

##### 2. Types d'Incidents courants
-   **Malware Infections :** exécution d'un fichier malveillant (*attachment*, exécutable, script).
-   **Security Breaches :** accès intentionnel et non autorisé à des données confidentielles.
-   **Data Leaks :** exposition de données confidentielles (attaque ou erreur humaine/configuration).
-   **Insider Attacks :** menace interne exploitant des accès légitimes.
-   **Denial of Service (DoS) :** saturation des ressources pour nuire à la disponibilité (*Availability*).

##### 3. Frameworks IR (SANS vs NIST) & Incident Response Plan (IRP)
-   **SANS Framework (6 phases — PICERL) :**
  -   **Preparation :** mise en place des ressources (équipe IR, outils, sensibilisation au *Phishing*).
  -   **Identification :** détection et qualification des comportements anormaux.
  -   **Containment :** isolation des hôtes compromis et désactivation des comptes pour limiter la propagation.
  -   **Eradication :** suppression complète du *malware* et de la persistance.
  -   **Recovery :** restauration depuis des *backups* sains et tests avant remise en production.
  -   **Lessons Learned :** réunion *post-mortem* pour analyser la *root cause* et améliorer la sécurité.
-   **NIST Framework (4 phases) :** *Preparation* $\rightarrow$ *Detection and Analysis* $\rightarrow$ *Containment, Eradication, and Recovery* $\rightarrow$ *Post Incident Activity*.
-   **Incident Response Plan (IRP) :** document formel validé par la direction définissant les rôles, la méthodologie IR, le plan de communication et l'*escalation path*.

##### 4. Outils techniques & Documentation opérationnelle
-   **Outils IR :**
  -   **SIEM :** centralise et corrèle les *logs* pour détecter les incidents.
  -   **AV (Antivirus) :** détecte les *malwares* connus sur un poste.
  -   **EDR (Endpoint Detection and Response) :** détecte les menaces avancées sur les *endpoints*, permet le *Containment* (isolation) et l'*Eradication* à distance.
-   **Playbooks vs Runbooks :**
  -   **Playbooks :** directives globales de réponse pour un scénario donné (ex. *Phishing*).
  -   **Runbooks :** procédures techniques détaillées étape par étape pour exécuter une action précise.
-   **Lab pratique :** investigation d'une campagne de *Phishing* (expéditeur : *Jeff Johnson*, *Threat Vector* : *Email Attachment*), identification des hôtes ayant téléchargé puis exécuté la charge utile, suivie du *Containment* et de l'*Eradication*.
