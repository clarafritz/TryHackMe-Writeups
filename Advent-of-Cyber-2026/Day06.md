### Writeup TryHackMe : Advent of Cyber 2026 - Jour 6 (hLLM Alone)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 6 - LLM Fundamentals & AI Security
- **Date :** 07/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le fonctionnement interne d'un **LLM** (*Large Language Model*), assimiler le mécanisme de **Next-Token Prediction** et l'architecture **Transformer**, identifier le phénomène d'**Hallucination**, et utiliser un assistant IA spécialisé pour analyser une attaque de **Phishing** et mener une recherche de sécurité par **Multi-stage Prompting**.

#### Ce qui a été fait dans la room
- **Compréhension du fonctionnement des LLM (Agent ELF) :**
  - Exploration pratique de la **Next-Token Prediction** (prédiction statistique mot par mot du token le plus probable à partir du contexte global analysé par le **Transformer**).
  - Mise en évidence des limites du modèle, notamment le risque d'**Hallucination** (génération d'informations fausses mais formulées avec assurance).
- **Analyse d'email de Phishing (Agent AIDE) :**
  - Soumission de l'email frauduleux reçu par les habitants de Wareville à l'agent **AIDE** (*AI Investigation and Detection Engine*).
  - Identification des indicateurs de compromission : usurpation du domaine expéditeur par **Typosquatting** (`warevile.thm` au lieu de `wareville.thm`), levier d'urgence et lien externe suspect (`https://tbfc-holiday-2026.thm/confirm`).
- **Recherche de sécurité par Multi-stage Prompting (Agent AIDE) :**
  - Application d'une approche par questions progressives pour cartographier les actifs critiques de **Wareville Harbour** (*Scope*, *Uncover risks*, *Build plan*).
  - Investigation ciblée et sécurisation interactive du capteur du phare (**Lighthouse Sensor** `DHT-58M` via console `PQ-08`).
