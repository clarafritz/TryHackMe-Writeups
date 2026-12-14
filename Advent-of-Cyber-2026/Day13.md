### Writeup TryHackMe : Advent of Cyber 2026 - Jour 13 (Neighbourhood Watch)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 13 - SOC Operations, SIEM & Alert Triage
- **Date :** 14/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le rôle d'un **Security Operations Centre (SOC)** et d'un **SIEM** dans la centralisation et l'analyse des journaux d'activité, distinguer un **événement**, un **log**, une **alerte** et un **incident confirmé**, et mener un triage rigoureux depuis l'analyse du contexte jusqu'à la passation (*hand-off*) d'une piste d'investigation.

#### Ce qui a été fait dans la room
- **Compréhension de la chaîne de détection (SIEM) :**
  - Distinction entre les sources de logs **hôtes** (*host sources*, ex. `SCHOOL-LAPTOP-03`, `GRID-TRAIN-01`) et **réseau** (*network sources*, pare-feux, DNS).
  - Suivi du cycle de vie d'une détection : collecte/ingestion des logs bruts, application de règles de corrélation pour lever une **alerte**, puis jugement de l'analyste pour qualifier l'activité.
- **Triage d'une activité légitime (Faux Positif / Activité attendue) :**
  - Analyse de l'alerte `Generator controller accessed` (`MCSKIDY-SOC` → `HOUSE-GENERATOR` à `08:05`).
  - Vérification du contexte via le calendrier de maintenance (*maintenance schedule*) confirmant un contrôle quotidien prévu à `08:05`, permettant de clôturer l'alerte proprement (*Expected activity*).
- **Investigation sur la coupure de courant (*Blackout*) et passation (*Hand-off*) :**
  - Analyse chronologique des logs autour de l'alerte `Grid controller heartbeat lost` sur `GRID-TRAIN-01` (`08:15`).
  - Isolation des preuves pertinentes : trois connexions sortantes vers une adresse IP externe non approuvée (`10.10.24.19`) à `08:13`, immédiatement suivies par l'arrêt du *heartbeat* à `08:14`.
  - Escalade de l'alerte (*Escalate for investigation*) en tant que piste sérieuse (*lead*) plutôt qu'incident confirmé, et rédaction d'une note de passation (*hand-off*) factuelle (actif affecté, observations, prochaine action) sans formuler d'hypothèse non prouvée sur l'identité de l'attaquant.
