### Writeup TryHackMe : IDS Fundamentals
-   **Parcours :** Cyber Security 101
-   **Module :** 11) Security Solutions
-   **Date :** 11/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le rôle d'un **IDS** (*Intrusion Detection System*), différencier ses modes de déploiement et de détection, connaître les modes de fonctionnement de **Snort** et savoir lire, créer et exécuter des règles Snort en temps réel ou sur un fichier **PCAP**.

#### Notions clés
##### 1. Rôle & Types d'IDS
-   **Rôle :** surveiller le trafic réseau ou l'activité d'un hôte après le passage du **firewall**, détecter les activités malveillantes et **alerter** les analystes (ne bloque pas activement, contrairement à un **IPS**).
-   **Modes de déploiement (*Deployment Modes*) :**
  -   **HIDS (*Host Intrusion Detection System*) :** installé sur chaque machine individuelle (visibilité fine sur l'hôte, mais gestion lourde à grande échelle).
  -   **NIDS (*Network Intrusion Detection System*) :** déployé sur le réseau pour surveiller tout le trafic de manière centralisée.
-   **Modes de détection (*Detection Modes*) :**
  -   **Signature-Based IDS :** détecte les attaques connues via une base de signatures (rapide et précis, mais aveugle face aux attaques **zero-day**).
  -   **Anomaly-Based IDS :** apprend un comportement normal (**baseline**) et alerte en cas de déviation (détecte les *zero-day*, mais génère plus de **faux positifs**).
  -   **Hybrid IDS :** combine signatures et analyse d'anomalies.

##### 2. Snort & ses 3 modes de fonctionnement
-   **Snort :** solution **IDS** open-source de référence.
-   **3 modes :**
  -   **Packet sniffer mode :** affiche les paquets en temps réel sans analyse de sécurité (diagnostic réseau).
  -   **Packet logging mode :** enregistre le trafic et les alertes dans un fichier **PCAP** pour une analyse ultérieure (**Forensics**).
  -   **NIDS mode :** mode principal ; surveille le trafic en temps réel selon les règles configurées et génère des alertes.

##### 3. Règles & Utilisation de Snort
-   **Fichiers clés :** répertoire `/etc/snort`, configuration `snort.lua` (`-c`), règles personnalisées dans `/etc/snort/rules/local.rules`.
-   **Format d'une règle :**
  -   `alert icmp any any -> $HOME_NET any (msg:"Ping Detected"; sid:10001; rev:1;)`
  -   Composants : *Action* (`alert`), *Protocol* (`icmp`), *Source IP / Port*, direction (`->`), *Destination IP / Port*, et métadonnées (`msg` : message d'alerte, `sid` : *Signature ID* unique, `rev` : numéro de révision).
-   **Commandes essentielles :**
  -   Temps réel sur interface (`-i`) : `sudo snort -q -l /var/log/snort -i lo -A alert_fast -c /etc/snort/snort.lua`
  -   Analyse d'une capture PCAP (`-r`) : `sudo snort -q -l /var/log/snort -r Intro_to_IDS.pcap -A alert_fast -c /etc/snort/snort.lua`
