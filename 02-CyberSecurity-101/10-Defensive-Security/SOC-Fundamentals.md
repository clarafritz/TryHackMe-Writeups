### Writeup TryHackMe : SOC Fundamentals
-   **Parcours :** Cyber Security 101
-   **Module :** 10) Defensive Security
-   **Date :** 01/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le fonctionnement fondamental d'un **SOC** (*Security Operations Center*), une équipe dédiée chargée de surveiller en continu (24/7) les réseaux et systèmes d'une organisation afin de détecter les activités suspectes et de limiter l'impact des incidents, à travers ses deux missions clés (**Detect** et **Respond**), ses trois piliers (**People**, **Process**, **Technology**) et un cas pratique de triage d'alerte sur un **SIEM**.

#### Notions clés
##### 1. Rôle, missions et piliers d'un SOC
-   **Mission générale :** Un SOC assure une surveillance centralisée et continue (*continuous monitoring*) de l'infrastructure informatique pour identifier les menaces avant qu'elles ne causent des dommages majeurs.
-   **Deux fonctions principales :**
  -   **Detect (Détection) :** repérer les vulnérabilités non corrigées, les tentatives d'accès non autorisées, les violations de politique de sécurité (*Policy Violations*) et les intrusions.
  -   **Respond (Réponse) :** intervenir rapidement dès qu'un incident est confirmé pour contenir son impact, soutenir l'équipe de réponse à incident et analyser sa cause première (*Root Cause Analysis*).
-   **Les trois piliers d'un SOC mature :**
  -   **People (Personnes) :** les analystes et ingénieurs qui analysent les alertes, filtrent les faux positifs et pilotent les investigations.
  -   **Process (Processus) :** les procédures standardisées (triage, signalement, réponse à incident, forensique) garantissant une réaction rapide et structurée.
  -   **Technology (Technologie) :** les solutions de sécurité centralisant la télémétrie et automatisant la détection et le blocage.

##### 2. Organisation humaine et rôles clés (`People`)
-   **Hiérarchie opérationnelle :**
  -   **SOC Analyst (Level 1) :** première ligne de défense chargée du triage initial des alertes (*Alert Triage*) pour évaluer leur gravité et remonter (*escalate*) les menaces réelles.
  -   **SOC Analyst (Level 2) :** approfondit l'investigation sur les incidents complexes en corrélant des données provenant de plusieurs sources.
  -   **SOC Analyst (Level 3) :** profil expert menant des recherches proactives de menaces (*Threat Hunting*) et pilotant les étapes critiques de confinement, d'éradication et de restauration.
  -   **Security Engineer :** déploie, configure et maintient l'infrastructure ainsi que les outils de sécurité du SOC.
  -   **Detection Engineer :** conçoit et affine les règles de détection (*Detection Rules*) utilisées par les solutions d'alerte pour repérer les comportements malveillants.
  -   **SOC Manager & CISO :** le *SOC Manager* supervise les opérations et les processus de l'équipe tout en rendant compte au *CISO* (RSSI).

##### 3. Processus d'investigation et solutions techniques (`Process` & `Technology`)
-   **Méthode des 5W (`Alert Triage`) :** grille d'analyse systématique permettant de qualifier chaque alerte avant création d'un ticket de signalement documenté avec preuves :
  -   **Who** (qui est à l'origine ou ciblé), **What** (quelle activité a déclenché l'alerte), **Where** (sur quel hôte ou adresse IP), **When** (horodatage précis), **Why** (contexte : activité malveillante ou autorisée).
-   **Briques technologiques principales :**
  -   **SIEM (*Security Information and Event Management*) :** collecte et corrèle les journaux (*logs*) de multiples sources réseau et système pour générer des alertes selon des règles de détection (outil dédié uniquement à la détection).
  -   **EDR (*Endpoint Detection and Response*) :** offre une visibilité détaillée en temps réel et historique sur l'activité des terminaux (*endpoints*) et permet d'exécuter des actions de réponse (isolation d'hôte, arrêt de processus).
  -   **Firewall (Pare-feu) :** contrôle et filtre le trafic réseau entrant et sortant à la frontière entre le réseau interne et externe selon des règles de sécurité.

##### 4. Mise en pratique : Triage d'une alerte SIEM (`Port Scan`)
-   **Prise en charge et analyse des logs (5W) :**
  -   Réclamation de l'alerte ouverte (`#167 - Port Scanning Activity Detected from IP: 10.0.0.8`) via *Acknowledge* afin d'inspecter les journaux réseau associés.
  -   **What :** activité de *Port Scan* identifiée par des connexions successives de `10.0.0.8` vers de multiples ports de `10.0.0.3` (`443`, `53`, `22`, `21`, `25`, `143`, `80`).
  -   **When :** `June 12, 2024 17:24`.
  -   **Where :** hôte de destination `10.0.0.3` (`JOE PC`).
  -   **Who :** hôte source `Nessus` (`10.0.0.8`).
  -   **Why :** activité intentionnelle (*Intended*) confirmée par la notification préalable de l'équipe d'évaluation des vulnérabilités (*Vulnerability Assessment*).
-   **Clôture de l'alerte :** vérification d'une réponse renvoyée par `10.0.0.3` vers `10.0.0.8` (port source `56927`), qualification de l'alerte en activité légitime et fermeture de l'incident.
