### Writeup TryHackMe : Introduction to SIEM
-   **Parcours :** Cyber Security 101
-   **Module :** 11) Security Solutions
-   **Date :** 07/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le rôle central d'un **SIEM** (*Security Information and Event Management*) dans un **SOC**, distinguer les sources de journaux (*Host-Centric* vs *Network-Centric*), maîtriser les mécanismes de collecte, normalisation et corrélation des logs, ainsi que le cycle d'investigation des alertes (*True Positive* vs *False Positive*).

#### Notions clés
##### 1. Sources de Logs & Limites sans SIEM
-   **Catégories de Log Sources :**
  -   **Host-Centric Log Sources :** événements locaux à une machine (accès fichiers, authentification, exécution de processus/PowerShell, modification de clés de registre).
  -   **Network-Centric Log Sources :** événements de communication réseau via *Firewall*, **IDS/IPS** ou routeurs (SSH, FTP, trafic Web, VPN, partages réseau).
-   **Défis sans SIEM :** dispersion sur de nombreuses sources (*Numerous Log Sources*), absence de centralisation (*No Centralization*), manque de contexte sans corrélation (*Limited Context*), volume trop élevé pour une analyse humaine (*Limited Analysis*) et hétérogénéité des formats (*Format Issues*).

##### 2. Architecture & Fonctionnalités d'un SIEM
-   **Cycle de fonctionnement :** *Collect data from sources* -> *Aggregate data* -> *Discover and detect threats* -> *Identify breaches and investigate alerts*.
-   **Fonctionnalités principales :**
  -   **Centralized Log Collection :** centralisation via agents légers (*lightweight agents*) ou APIs.
  -   **Parsing & Normalization :** découpage des logs bruts en champs structurés (*Parsing*) puis conversion vers un format homogène unique (*Normalization*).
  -   **Correlation of Logs :** mise en relation d'événements issus de plusieurs sources sur une fenêtre temporelle pour révéler un scénario d'attaque (ex. mouvement latéral ou exfiltration).
  -   **Real-time Alerting :** déclenchement d'alertes via des règles de détection (*Detection Rules*).
  -   **Dashboards and Reporting :** visualisation synthétique des métriques et alertes (ex. Splunk, ELK).

##### 3. Log Ingestion & Alert Investigation
-   **Emplacements Linux courants :** `/var/log/httpd` ou `/var/log/apache` (HTTP), `/var/log/cron` (tâches planifiées), `/var/log/auth.log` et `/var/log/secure` (authentification), `/var/log/kern` (noyau).
-   **Méthodes d'ingestion (*Log Ingestion*) :**
  -   **Agent / Forwarder :** agent léger installé sur l'*endpoint* (ex. *Splunk Forwarder*).
  -   **Syslog :** protocole réseau d'envoi de logs en temps réel.
  -   **Manual Upload :** import ponctuel de fichiers hors ligne (*offline data*).
  -   **Port-Forwarding :** écoute du SIEM sur un port dédié recevant les flux des *endpoints*.
-   **Règles de détection & Qualification d'alerte :**
  -   Exemples de règles Windows (`WinEventLog`) : `EventID 104` (*Event Log Cleared*) ou `EventCode 4688` + `NewProcessName` contenant `whoami`.
  -   **False Positive :** fausse alerte légitime nécessitant d'ajuster la règle (*tuning the rule*).
  -   **True Positive :** menace avérée imposant l'investigation, le contact de l'*asset owner*, l'isolation de l'hôte (*isolate infected host*) et le blocage de l'IP suspecte.
