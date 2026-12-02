### Writeup TryHackMe : Advent of Cyber 2026 - Jour 1 (Qui est à la maison ?)
* **Parcours :** Advent of Cyber 2026
* **Module :** Jour 1 - Comptes utilisateurs et journaux Windows
* **Date :** 02/12/2026
* **Niveau :** Débutant

---

#### Objectifs de la Room
Auditer un poste de travail sous ElfOS (environnement Windows) afin d'identifier un compte utilisateur non autorisé resté actif dans Wareville, vérifier l'historique de création et de connexion des comptes, puis neutraliser l'intrus.

#### Ce qui a été fait dans la room
* **Inventaire des comptes (`Utilisateurs et groupes locaux`) :**
  * Liste des comptes présents dans `Utilisateurs` et vérification des membres du groupe `Administrateurs` pour repérer les comptes à privilèges élevés.
* **Analyse des journaux (`Observateur d'événements > Sécurité`) :**
  * Filtrage sur l'**Event ID `4720`** pour identifier les comptes créés récemment.
  * Filtrage sur l'**Event ID `4624`** pour repérer les connexions réussies survenues après le départ des habitants (entre le 30/11 à 18h et le 01/12 à 8h).
* **Recoupement et remédiation :**
  * Vérification des alibis via le tableau de bord et la messagerie interne (distinction entre le nouveau stagiaire légitime et l'imposteur).
  * Désactivation du compte malveillant dans ses propriétés (`Général > Compte désactivé`) afin de bloquer son accès tout en conservant les traces d'audit.
