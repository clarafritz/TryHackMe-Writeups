### Writeup TryHackMe : Firewall Fundamentals
-   **Parcours :** Cyber Security 101
-   **Module :** 11) Security Solutions
-   **Date :** 10/12/2026
-   **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre le rôle d'un **firewall**, différencier ses principaux types, connaître la structure d'une règle de filtrage et manipuler les pare-feux natifs de Windows et Linux.

#### Notions clés
##### 1. Rôle & Types de Firewalls
-   **Rôle :** filtrer le trafic entrant (*incoming*) et sortant (*outgoing*) d'un appareil ou réseau selon des règles prédéfinies.
-   **4 types principaux :**
  -   **Stateless Firewall (OSI 3-4) :** filtre chaque paquet isolément sans mémoire des connexions précédentes (rapide mais basique).
  -   **Stateful Firewall (OSI 3-4) :** garde en mémoire l'état des connexions actives (*state table*) pour autoriser/bloquer la suite d'une session.
  -   **Proxy Firewall (OSI 7) :** intermédiaire qui inspecte le contenu applicatif des paquets, masque l'IP interne et filtre le contenu.
  -   **Next-Generation Firewall — NGFW (OSI 3-7) :** combine inspection approfondie (*Deep Packet Inspection*), **IPS**, analyse heuristique et déchiffrement SSL/TLS.

##### 2. Règles de Firewall
-   **Structure d'une règle :** *Source IP*, *Destination IP*, *Port*, *Protocol*, *Action* et *Direction*.
-   **Actions :** *Allow* (autoriser), *Deny* (bloquer), *Forward* (rediriger vers une machine/un segment interne).
-   **Directions :** *Inbound* (trafic entrant), *Outbound* (trafic sortant), *Forward* (trafic routé).

##### 3. Pare-feux Windows & Linux
-   **Windows Defender Firewall :**
  -   Gère deux profils réseau via **NLA** : *Private networks* (confiance) et *Guest or public networks* (public).
  -   Console *Advanced settings* : création de règles personnalisées (attention au *Local port* vs *Remote port* et à ne pas bloquer le RDP `3389`).
-   **Linux Netfilter :**
  -   **Netfilter :** moteur de filtrage intégré au noyau Linux.
  -   **Outils :** `iptables` (historique), `nftables` (successeur d'`iptables`), `firewalld` (zones réseau) et `ufw` (interface simplifiée).
  -   **Commandes `ufw` :** `ufw status`, `ufw enable/disable`, `ufw default deny outgoing`, `ufw deny 22/tcp`, `ufw status numbered`, `ufw delete <id>`.
