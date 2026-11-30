# 🛰️ TP – Analyse du Cœur de Réseau 5G avec Wireshark

> **Travaux Pratiques – Réseaux 5G Standalone (SA)**  
> Déploiement d'un cœur 5G Open5GS via Docker + Analyse de captures Wireshark

---

## 📚 Table des Matières

- [Objectifs du TP](#-objectifs-du-tp)
- [Architecture du Réseau 5G SA](#-architecture-du-réseau-5g-sa)
- [Environnement et Prérequis](#-environnement-et-prérequis)
- [Déploiement du Cœur 5G](#-déploiement-du-cœur-5g)
- [Composants du Cœur 5G (NFs)](#-composants-du-cœur-5g-nfs)
- [Configuration Réseau Observée](#-configuration-réseau-observée)
- [Scénarios Étudiés](#-scénarios-étudiés)
  - [Scénario 1 – NG Setup (gNB → AMF)](#scénario-1--ng-setup-gnb--amf)
  - [Scénario 2 – Enregistrement UE (Registration)](#scénario-2--enregistrement-ue-registration)
  - [Scénario 3 – Établissement de Session PDU](#scénario-3--établissement-de-session-pdu)
  - [Scénario 4 – Plan Utilisateur (GTP-U)](#scénario-4--plan-utilisateur-gtp-u)
  - [Scénario 5 – Désenregistrement UE](#scénario-5--désenregistrement-ue)
- [Analyse Wireshark – Protocoles Observés](#-analyse-wireshark--protocoles-observés)
- [Résultats et Observations](#-résultats-et-observations)
- [Fichiers du TP](#-fichiers-du-tp)
- [Références](#-références)

---

## 🎯 Objectifs du TP

Ce TP a pour objectifs de :

1. **Déployer** un cœur de réseau 5G Standalone (SA) complet en utilisant [Open5GS](https://open5gs.org/) et [UERANSIM](https://github.com/aligungr/UERANSIM) via Docker
2. **Capturer** les échanges entre les fonctions réseau (Network Functions) sur les différentes interfaces
3. **Analyser** les traces Wireshark pour comprendre les procédures 5G NAS/NGAP/PFCP/GTP-U
4. **Identifier** les messages clés lors de l'enregistrement d'un UE, l'établissement d'une session PDU et le transfert de données

---

## 🏗️ Architecture du Réseau 5G SA

```
                        ┌──────────────────────────────────────┐
                        │           5G Core Network             │
  ┌──────┐    N1/N2     │  ┌─────┐  ┌──────┐  ┌──────┐        │
  │  UE  │◄────────────►│  │ AMF │  │ SMF  │  │  UPF │        │
  └──────┘              │  └──┬──┘  └──┬───┘  └──┬───┘        │
      │                 │     │  SBI   │    N4    │             │
  N1 (NAS)             │  ┌──▼──────────────┐    │N3           │
      │                 │  │      NRF        │    │             │
  ┌───▼──┐    N2/NGAP  │  └─────────────────┘    │             │
  │ gNB  │◄────────────►│  ┌──────┐ ┌──────┐     │             │
  └───┬──┘              │  │ AUSF │ │ UDM  │     │             │
      │                 │  └──────┘ └──────┘     │             │
      │   N3 (GTP-U)   │  ┌──────┐ ┌──────┐     │             │
      └────────────────►│  │ UDR  │ │ PCF  │     │             │
                        │  └──────┘ └──────┘     │             │
                        │  ┌──────┐ ┌──────┐     │             │
                        │  │ NSSF │ │ BSF  │     │             │
                        │  └──────┘ └──────┘     │             │
                        └────────────────────────┼────────────┘
                                                 │ N6
                                            ┌────▼────┐
                                            │Internet │
                                            └─────────┘
```

### Interfaces Clés

| Interface | Entre         | Protocole    | Description                          |
|-----------|---------------|--------------|--------------------------------------|
| N1        | UE ↔ AMF     | NAS-5GS      | Signalisation UE (via gNB)           |
| N2        | gNB ↔ AMF    | NGAP/SCTP    | Interface Radio-Core (port 38412)    |
| N3        | gNB ↔ UPF    | GTP-U/UDP    | Plan utilisateur (port 2152)         |
| N4        | SMF ↔ UPF    | PFCP/UDP     | Contrôle du plan utilisateur (8805)  |
| N6        | UPF ↔ Internet | IP         | Accès Internet                       |
| SBI       | NFs ↔ NFs    | HTTP/2 REST  | Service-Based Interface (port 7777)  |

---

## 🛠️ Environnement et Prérequis

### Système Hôte

- **OS :** Ubuntu 22.04 LTS
- **Docker :** v22.0.5+
- **Docker Compose :** v2.14+
- **Wireshark :** v3.6+ (avec dissecteurs NGAP/NAS-5GS/PFCP/GTP-U)

### Logiciels Utilisés

| Composant     | Projet           | Version       |
|---------------|------------------|---------------|
| Cœur 5G       | Open5GS          | v2.8.0        |
| Simulateur RAN| UERANSIM         | Dernière      |
| Conteneurisation | Docker Compose| v2.14+        |
| Analyse trafic | Wireshark / tshark | v3.6+     |

### Cloner le Projet

```bash
git clone https://github.com/maryem37/5g-core-wireshark-analysis.git
cd 5g-core-wireshark-analysis
```

---

## 🚀 Déploiement du Cœur 5G

### 1. Récupérer les images Docker

```bash
docker pull ghcr.io/herlesupreeth/docker_open5gs:master
docker tag ghcr.io/herlesupreeth/docker_open5gs:master docker_open5gs

docker pull ghcr.io/herlesupreeth/docker_ueransim:master
docker tag ghcr.io/herlesupreeth/docker_ueransim:master docker_ueransim
```

### 2. Configurer l'environnement

```bash
cp .env.example .env
# Adapter MCC, MNC, TAC, et les adresses IP selon vos besoins
# Valeurs utilisées dans ce TP :
#   MCC = 001
#   MNC = 01
#   TAC = 1
```

### 3. Lancer le Cœur 5G (mode SA)

```bash
docker compose -f sa-deploy.yaml up -d
```

### 4. Vérifier que tous les conteneurs sont actifs

```bash
docker compose -f sa-deploy.yaml ps
```

Exemple de sortie attendue :

```
NAME        STATUS
mongo       Up
webui       Up
nrf         Up
scp         Up
amf         Up
smf         Up
upf         Up
ausf        Up
udm         Up
udr         Up
pcf         Up
nssf        Up
bsf         Up
```

### 5. Provisionner un abonné (UE)

Accéder à l'interface web Open5GS sur `http://localhost:9999` :

```
IMSI   : 001011234567895
Clé K  : (selon votre configuration SIM)
OPc    : (selon votre configuration SIM)
DNN    : internet
SST    : 1
```

### 6. Lancer UERANSIM (gNB + UE)

```bash
# Démarrer le gNB simulé
docker compose -f nr-gnb.yaml up -d

# Démarrer le UE simulé
docker compose -f nr-ue.yaml up -d
```

### 7. Capturer le trafic avec Wireshark/tcpdump

```bash
# Capturer sur l'interface Docker bridge (ex: br-xxxxxxxx)
sudo tcpdump -i br-<id> -w tp1_5g.pcap

# Ou cibler les ports spécifiques :
# NGAP  → port 38412 (SCTP)
# GTP-U → port 2152 (UDP)
# PFCP  → port 8805 (UDP)
# SBI   → port 7777 (TCP/HTTP2)
```

---

## 📦 Composants du Cœur 5G (NFs)

| NF    | Nom Complet                    | Adresse IP     | Port  | Rôle                                             |
|-------|--------------------------------|----------------|-------|--------------------------------------------------|
| NRF   | Network Repository Function    | 172.22.0.12    | 7777  | Registre central des NFs (découverte de services)|
| SCP   | Service Communication Proxy    | 172.22.0.35    | 7777  | Proxy SBI (routage des messages)                 |
| AMF   | Access & Mobility Function     | 172.22.0.10    | 38412 | Gestion mobilité, authentification, N2/N1        |
| SMF   | Session Management Function    | 172.22.0.7     | 7777  | Gestion sessions PDU, contrôle UPF via PFCP      |
| UPF   | User Plane Function            | 172.22.0.8     | 2152  | Routage données utilisateur (GTP-U/N3/N6)        |
| AUSF  | Authentication Server Function | 172.22.0.11    | 7777  | Authentification 5G-AKA / EAP-AKA'              |
| UDM   | Unified Data Management        | 172.22.0.13    | 7777  | Gestion données abonnés (SUPI/SUCI)              |
| UDR   | Unified Data Repository        | —              | —     | Base de données abonnés                          |
| PCF   | Policy Control Function        | 172.22.0.27    | 7777  | Contrôle des politiques QoS                      |
| NSSF  | Network Slice Selection        | 172.22.0.28    | 7777  | Sélection des network slices                     |
| BSF   | Binding Support Function       | —              | —     | Liaison sessions PCF                             |

---

## 🌐 Configuration Réseau Observée

Données extraites des logs Open5GS et de la capture PCAP :

```
Réseau Docker     : 172.22.0.0/24
PLMN              : MCC=001 / MNC=01
TAC               : 1
CellID            : 0x10
AMF Region        : 2 / Set : 1
S-NSSAI           : SST=1 / SD=0xFFFFFF (slice par défaut)
DNN               : internet
Pool IP UEs       : 192.168.100.0/24
```

---

## 📡 Scénarios Étudiés

### Scénario 1 – NG Setup (gNB → AMF)

**Interface :** N2 (NGAP/SCTP, port 38412)

Avant tout enregistrement UE, le gNB (UERANSIM) établit une connexion NGAP avec l'AMF.

#### Séquence de Messages

```
gNB ──────── NGSetupRequest ──────────────► AMF
              (PLMN: 001/01, TAC: 1,
               CellID: 0x10)

gNB ◄─────── NGSetupResponse ─────────────  AMF
              (AMFName: open5gs-amf0,
               GUAMI: region=2, set=1)
```

#### Filtre Wireshark
```
ngap.procedureCode == 21
```

---

### Scénario 2 – Enregistrement UE (Registration)

**Interfaces :** N1 (NAS-5GS), N2 (NGAP), SBI (HTTP/2)

Le UE s'enregistre auprès du réseau. Cette procédure implique l'authentification 5G-AKA et la configuration de sécurité.

#### Logs Observés (AMF)

```
11/29 11:59:16 → InitialUEMessage reçu
                 RAN_UE_NGAP_ID[1] AMF_UE_NGAP_ID[1]
                 TAC[1] CellID[0x10]

11/29 11:59:16 → SUCI reçu : suci-0-001-01-0000-0-0-1234567895
                 → UE INCONNU (1er enregistrement)
                 → Nombre d'AMF-UEs : 1

11/29 11:59:16 → Registration Request (NAS)
11/29 11:59:16 → [AUSF] Authentification 5G-AKA
11/29 11:59:16 → [UDM] Récupération profil abonné
11/29 11:59:16 → Registration Complete
                 IMSI : 001011234567895
                 DNN  : internet
                 S-NSSAI : SST=1 SD=0xffffff
```

#### Séquence Complète

```
UE ──── Registration Request (SUCI) ─────► gNB ──► AMF
AMF ──────────────────────────────────────────────► AUSF  (Nausf-UEAuthentication)
AUSF ─────────────────────────────────────────────► UDM   (Nudm-UEAuthentication)
UDM ──── 5G-AKA Vector ──────────────────────────► AUSF
AUSF ─── Auth Challenge ──────────────────────────► AMF
AMF ──── Authentication Request (NAS) ───────────► UE
UE ───── Authentication Response (RES*) ─────────► AMF
AMF ──────────────────────────────────────────────► AUSF  (Confirmation RES*)
AMF ──── Security Mode Command (NAS) ────────────► UE
UE ───── Security Mode Complete (NAS) ───────────► AMF
AMF ──────────────────────────────────────────────► UDM   (Nudm-SDM : profil)
AMF ──────────────────────────────────────────────► PCF   (Npcf-AMPolicyControl)
AMF ──── Registration Accept (NAS) ──────────────► UE
UE ───── Registration Complete (NAS) ────────────► AMF
```

#### Filtres Wireshark

```wireshark
# Messages NAS Registration
nas-5gs.mm.msg_type == 65   ← Registration Request
nas-5gs.mm.msg_type == 66   ← Registration Accept
nas-5gs.mm.msg_type == 67   ← Registration Complete

# Authentification
nas-5gs.mm.msg_type == 86   ← Authentication Request
nas-5gs.mm.msg_type == 87   ← Authentication Response

# Sécurité NAS
nas-5gs.mm.msg_type == 93   ← Security Mode Command
nas-5gs.mm.msg_type == 94   ← Security Mode Complete

# Tous les messages NAS
nas-5gs
```

---

### Scénario 3 – Établissement de Session PDU

**Interfaces :** N1 (NAS), N2 (NGAP), SBI (HTTP/2 SMF), N4 (PFCP)

Après l'enregistrement, le UE demande l'établissement d'une session de données (PDU Session).

#### Logs Observés

```
# SMF Log
11/29 11:59:16 → [SMF] Nouvelle UE Session ajoutée (total: 1)
                 UE SUPI: imsi-001011234567895
                 DNN: internet
                 IPv4: 192.168.100.2

# UPF Log
11/29 11:59:16 → UE F-SEID[UP:0x51a CP:0x866]
                 APN: internet
                 PDN-Type: IPv4
                 IP: 192.168.100.2
```

#### Séquence des Messages

```
UE ──── PDU Session Establishment Request ───────► AMF (NAS)
AMF ─────────────────────────────────────────────► SMF (Nsmf-PDUSession-Create)
SMF ─────────────────────────────────────────────► UDM (Nudm-SDM : profil session)
SMF ─────────────────────────────────────────────► PCF (Npcf-SMPolicyControl)
PCF ─── Règles QoS ──────────────────────────────► SMF
SMF ─── PFCP Session Establishment Request ──────► UPF  (N4)
UPF ─── PFCP Session Establishment Response ─────► SMF  (N4)
SMF ─────────────────────────────────────────────► AMF  (réponse session créée)
AMF ─── PDU Session Resource Setup Request ──────► gNB (NGAP/N2)
gNB ─── PDU Session Resource Setup Response ─────► AMF (NGAP/N2)
AMF ─── PDU Session Establishment Accept ────────► UE  (NAS)
        (IP UE: 192.168.100.2, DNN: internet)
```

#### Filtres Wireshark

```wireshark
# PDU Session NAS
nas-5gs.sm.msg_type == 193   ← PDU Session Establishment Request
nas-5gs.sm.msg_type == 194   ← PDU Session Establishment Accept
nas-5gs.sm.msg_type == 198   ← PDU Session Modification Command

# PFCP (N4 - SMF ↔ UPF)
pfcp                             ← Tous messages PFCP
pfcp.message_type == 50          ← Session Establishment Request
pfcp.message_type == 51          ← Session Establishment Response
pfcp.message_type == 54          ← Session Modification Request

# NGAP PDU Session
ngap.procedureCode == 29         ← PDUSessionResourceSetupRequest
```

---

### Scénario 4 – Plan Utilisateur (GTP-U)

**Interface :** N3 (gNB ↔ UPF, GTP-U/UDP port 2152)

Une fois la session établie, le trafic utilisateur transite via des tunnels GTP-U encapsulés entre le gNB et l'UPF.

#### Structure GTP-U

```
┌────────────────────────────────────────────────┐
│  Ethernet / IP (172.22.x.x)                    │
│  UDP dport=2152                                 │
│  GTP-U Header                                  │
│  ┌────────────────────────────────────────────┐│
│  │  Paquet IP interne (192.168.100.x)         ││
│  │  (Trafic UE : HTTP, DNS, ICMP, etc.)       ││
│  └────────────────────────────────────────────┘│
└────────────────────────────────────────────────┘
```

#### Filtres Wireshark

```wireshark
# Trafic GTP-U global
gtp

# Paquets GTP-U données (G-PDU)
gtp.message == 0xff

# Trafic interne (UE IP dans tunnel GTP)
gtp and ip.src == 192.168.100.2

# DNS dans tunnel GTP
gtp and dns

# ICMP dans tunnel GTP
gtp and icmp
```

---

### Scénario 5 – Désenregistrement UE

**Interface :** N1/N2 (NAS/NGAP)

Le UE se désenregistre du réseau (ex : extinction du terminal).

#### Logs Observés

```
11/29 12:03:48 → [AMF] Nombre de gNB-UEs : 0 (UE retiré)
11/29 12:04:03 → [UPF] Session UPF supprimée
```

#### Filtre Wireshark

```wireshark
nas-5gs.mm.msg_type == 69   ← Deregistration Request (UE-initiated)
nas-5gs.mm.msg_type == 70   ← Deregistration Accept
```

---

## 🔬 Analyse Wireshark – Protocoles Observés

### Ouvrir la Capture

```bash
wireshark tp1_5g.pcap
```

### Filtres Essentiels par Interface

| Interface | Filtre Wireshark            | Description                          |
|-----------|-----------------------------|--------------------------------------|
| N2 (NGAP) | `ngap`                      | Toute signalisation N2 gNB↔AMF       |
| N1 (NAS)  | `nas-5gs`                   | Messages NAS UE (encapsulés dans NGAP)|
| N4 (PFCP) | `pfcp`                      | Sessions UPF contrôlées par SMF      |
| N3 (GTP)  | `gtp`                       | Tunnel données utilisateur           |
| SBI       | `http2`                     | APIs REST entre NFs (HTTP/2)         |
| SCTP      | `sctp`                      | Transport NGAP                       |

### Décoder HTTP/2 sur port 7777

Si le trafic SBI apparaît comme TCP brut :
1. Clic droit sur un paquet TCP port 7777
2. **Decode As... → HTTP2**

### Vue Statistiques

```bash
# Hiérarchie des protocoles
tshark -r tp1_5g.pcap -q -z io,phs

# Conversations
tshark -r tp1_5g.pcap -q -z conv,ip

# Flux NAS uniquement
tshark -r tp1_5g.pcap -Y "nas-5gs" -V
```

---

## 📊 Résultats et Observations

### Enregistrements UE Capturés

| Heure        | Événement                    | IMSI              | IP Assignée      |
|--------------|------------------------------|-------------------|------------------|
| 11:59:16     | 1er enregistrement (nouveau) | 001011234567895   | 192.168.100.2    |
| 12:04:03     | 2ème enregistrement (connu)  | 001011234567895   | 192.168.100.3    |
| 15:01:33     | 3ème enregistrement (connu)  | 001011234567895   | 192.168.100.4    |

### Fonctions Réseau Enregistrées au NRF

Toutes les NFs suivantes se sont enregistrées avec succès auprès du NRF :

```
✅ SCP   – 172.22.0.35:7777
✅ AMF   – 172.22.0.10:7777  (NGAP: 172.22.0.10:38412)
✅ SMF   – 172.22.0.7:7777   (PFCP: 172.22.0.7:8805)
✅ UPF   – 172.22.0.8:8805   (GTP-U: 172.22.0.8:2152)
✅ AUSF  – 172.22.0.11:7777
✅ UDM   – 172.22.0.13:7777
✅ PCF   – 172.22.0.27:7777
✅ NSSF  – 172.22.0.28:7777
```

### Association PFCP (N4)

```
SMF (172.22.0.7) ←── PFCP Association ───► UPF (172.22.0.8)
Port PFCP : 8805/UDP
Statut    : ✅ Associé avec succès
```

### Observations Clés

1. **Première registration** : Le UE utilise un SUCI (identifiant chiffré), l'AMF ne le connaît pas, il déclenche une authentification complète 5G-AKA via l'AUSF et l'UDM.

2. **Registrations suivantes** : Le UE est reconnu par son 5G-S-TMSI ou SUCI, la procédure est allégée (pas de nouvelle authentification complète dans certains cas).

3. **PDU Session** : À chaque enregistrement réussi, une session PDU est établie sur le DNN `internet`, une IP de la plage `192.168.100.0/24` est assignée au UE.

4. **Plan utilisateur** : Le trafic GTP-U circule entre le gNB (UERANSIM) et l'UPF sur le port UDP 2152.

5. **Service-Based Interface** : Toutes les communications entre NFs utilisent HTTP/2 sur le port 7777 via le SCP comme proxy.

---

## 📁 Fichiers du TP

| Fichier / Dossier        | Description                                        |
|--------------------------|----------------------------------------------------|
| `tp1_5g.pcap`            | Capture Wireshark complète de la session TP        |
| `sa-deploy.yaml`         | Docker Compose – Déploiement 5G SA                 |
| `nr-gnb.yaml`            | Docker Compose – gNB UERANSIM                      |
| `nr-ue.yaml`             | Docker Compose – UE UERANSIM                       |
| `amf/amf.yaml`           | Configuration AMF (PLMN, TAC, sécurité NAS)        |
| `smf/smf.yaml`           | Configuration SMF (DNN, PFCP, pool IP)             |
| `upf/upf.yaml`           | Configuration UPF (GTP-U, N6)                      |
| `log/amf.log`            | Logs AMF (enregistrements, NAS)                    |
| `log/smf.log`            | Logs SMF (sessions PDU, PFCP)                      |
| `log/upf.log`            | Logs UPF (tunnels GTP-U)                           |
| `log/ausf.log`           | Logs AUSF (authentification 5G-AKA)               |
| `log/nrf.log`            | Logs NRF (enregistrement des NFs)                  |

---

## 📖 Références

- [Open5GS Documentation](https://open5gs.org/open5gs/docs/)
- [UERANSIM GitHub](https://github.com/aligungr/UERANSIM)
- [3GPP TS 23.501 – System Architecture for 5G](https://www.3gpp.org/ftp/Specs/archive/23_series/23.501/)
- [3GPP TS 24.501 – NAS Protocol for 5G](https://www.3gpp.org/ftp/Specs/archive/24_series/24.501/)
- [3GPP TS 38.413 – NGAP Protocol](https://www.3gpp.org/ftp/Specs/archive/38_series/38.413/)
- [3GPP TS 29.244 – PFCP Protocol](https://www.3gpp.org/ftp/Specs/archive/29_series/29.244/)
- [docker_open5gs – herlesupreeth](https://github.com/herlesupreeth/docker_open5gs)
- [Wireshark 5G/NR Dissectors](https://wiki.wireshark.org/5G_NR)

---

## 👩‍💻 Auteure

**Mariem Kbaier** – `mariem.kbaier@enis.tn`  
École Nationale d'Ingénieurs de Sfax (ENIS)

---

> *Ce TP fait partie d'un cours sur les Réseaux Mobiles 5G. Les captures et logs présentés ont été générés dans un environnement de simulation containerisé.*
