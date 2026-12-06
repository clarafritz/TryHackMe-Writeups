### Writeup TryHackMe : Logs Fundamentals
-   **Parcours :** Cyber Security 101
-   **Module :** 10) Defensive Security
-   **Date :** 06/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le rôle des **Logs** dans une investigation cybersécurité, identifier les différentes catégories de journaux, analyser des **Windows Event Logs** via **Event Viewer** (filtrage par **Event ID**) et inspecter des **Web Server Access Logs** en ligne de commande sous Linux (`cat`, `grep`, `less`).

#### Notions clés
##### 1. Rôle & Types de Logs
-   **Définition :** empreintes numériques (*digital footprints*) enregistrant chaque activité système, réseau ou applicative.
-   **Use Cases :** *Security Events Monitoring* (détection temps réel), *Incident Investigation & Forensics* (*root cause analysis*), *Troubleshooting* (diagnostic d'erreurs), *Performance Monitoring* et *Auditing & Compliance*.
-   **Catégories de Logs :**
  -   **System Logs :** activités de l'OS (*startup/shutdown*, *drivers*, erreurs matérielles).
  -   **Security Logs :** authentification, autorisation, gestion des comptes et politiques de sécurité.
  -   **Application Logs :** événements et erreurs internes aux logiciels.
  -   **Audit Logs :** changements système et accès aux données (conformité).
  -   **Network Logs :** trafic réseau entrant/sortant (*incoming/outgoing traffic*) et *Firewall*.
  -   **Access Logs :** accès aux ressources (serveurs web, bases de données, API).

##### 2. Analyse des Windows Event Logs (Event Viewer)
-   **Outil :** **Event Viewer** (*Observateur d'événements*) permettant de consulter les journaux `Application`, `System` et `Security`, et d'isoler des événements via **Filter Current Log**.
-   **Event IDs critiques (journal `Security`) :**
  -   `4624` : *Logon success* (connexion réussie)
  -   `4625` : *Logon failure* (échec de connexion)
  -   `4634` : *Logoff* (déconnexion)
  -   `4720` : *User account created* (création d'un compte)
  -   `4722` : *User account enabled* (activation d'un compte)
  -   `4724` : *Password reset attempt* (tentative de réinitialisation de mot de passe)
  -   `4725` / `4726` : *User account disabled / deleted*

##### 3. Analyse des Web Server Access Logs (Apache)
-   **Structure d'un log (`/var/log/apache2/access.log`) :** *IP Address*, *Timestamp*, *HTTP Method* (`GET`, `POST`, etc.) + *URL*, *Status Code* (`200`, `404`, `500`...) et *User-Agent*.
-   **Commandes d'analyse manuelle (Linux) :**
  -   `cat` : afficher ou fusionner des fichiers de logs après rotation (`cat log1 log2 > combined.log`).
  -   `grep` : filtrer les lignes contenant un motif précis (`grep "172.16.0.1" access.log`).
  -   `less` : lire un fichier volumineux page par page (`/` pour rechercher, `n` / `N` pour naviguer entre les occurrences).
