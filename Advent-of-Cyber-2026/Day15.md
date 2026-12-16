### Writeup TryHackMe : Advent of Cyber 2026 - Jour 15 (Who Turned Out the Lights?)
- **Parcours :** Advent of Cyber 2026
- **Module :** Jour 15 - Network Traffic Analysis with Wireshark
- **Date :** 16/12/2026
- **Niveau :** Débutant

---

#### Objectifs de la Room
Comprendre la structure d'un paquet réseau et le principe d'une capture de trafic (`.pcap` / `.pcapng`), prendre en main **Wireshark** (panneaux, colonnes, filtres d'affichage, *Follow Stream*) et analyser une capture réseau réelle pour reconstituer l'attaque des *GET Bandits* responsable de la coupure de courant à Wareville.

#### Ce qui a été fait dans la room
- **Fondamentaux du trafic réseau :**
  - Identification des éléments clés d'un paquet : adresse IP source (*From*), adresse IP destination (*To*), protocole applicatif/transport (`HTTP`, `DNS`, `TCP`) et données utiles (*payload*).
  - Compréhension du rôle d'un fichier **PCAP** (*Packet Capture*) : enregistrement brut et chronologique de tous les paquets traversant une interface réseau.
- **Prise en main de Wireshark (`training.pcapng`) :**
  - Navigation dans les trois panneaux principaux : **Packet List** (liste chronologique avec colonnes `No.`, `Time`, `Source`, `Destination`, `Protocol`, `Length`, `Info`), **Packet Details** (décodage couche par couche) et **Packet Bytes** (octets bruts).
  - Application de **Display Filters** (`http`, `http.request.uri == "/login"`) pour éliminer le bruit et cibler le trafic web.
  - Utilisation de **Follow > HTTP Stream** pour reconstruire une conversation HTTP complète en clair et inspection du panneau *Packet Details* pour lire un en-tête `Authorization: Basic` décodé automatiquement depuis Base64 par Wireshark.
- **Investigation du blackout (`blackout.pcapng`) :**
  - Filtrage du trafic HTTP et identification du **User-Agent** spécifique de l'attaquant (`GET-Bandits/1.0`) servant de signature récurrente.
  - Repérage de la requête malveillante `POST /admin/blackout` et extraction des identifiants utilisés (`gridops:blackout`) via l'en-tête `Authorization`.
  - Suivi des flux HTTP (*Follow HTTP Stream*) et filtrage par adresse IP (`ip.addr == ...`) sur les échanges de commande/contrôle (`/checkin?id=...`) pour récupérer le flag caché dans les réponses.
