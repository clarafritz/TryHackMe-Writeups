### Writeup TryHackMe : Advent of Cyber 2026 - Jour 3 (Gone Hamishing)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 3 - Phishing et Social Engineering
- **Date :** 04/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre les leviers psychologiques du **Social Engineering** utilisés lors d'une campagne de **Phishing** (*Authority*, *Enticing Offer*, *Urgency*), identifier les cinq **Red Flags** permettant de repérer un e-mail frauduleux, et trier la boîte de réception de Wareville pour distinguer les messages légitimes des tentatives de phishing.

#### Ce qui a été fait dans la room
- **Analyse des mécanismes de Social Engineering :**
  - Identification des trois leviers psychologiques exploités sur les habitants de Wareville (*Authority* de l'employeur, promesse d'un congé payé en décembre, *Urgency*) et de l'impact de l'IA sur la personnalisation des campagnes de phishing.
- **Contrôle des cinq Red Flags sur les e-mails :**
  - Vérification de l'adresse réelle du **Sender** par rapport au **Display Name** (`TBFC HR`).
  - Détection des **Lookalike Domains** / **Typosquatting** (`wareviIle.thm` avec un `I` majuscule, `wareville-hr.thm`, `warevile.thm`).
  - Survol (**Hover**) des liens et boutons avant tout clic pour inspecter la véritable URL de destination, repérage de l'urgence artificielle et des salutations génériques, et recours à une **Out-of-Band Verification** (vérification par un autre canal) en cas de doute.
- **Triage de la boîte de réception (`Wareville Mail` - Static Site) :**
  - Analyse méthodique de chaque e-mail (*Sender*, destination, requête) afin de classifier les messages légitimes et les tentatives de phishing jusqu'à l'obtention du flag.
