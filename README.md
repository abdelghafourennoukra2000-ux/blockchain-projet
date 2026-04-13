# 📘 Guide d'utilisation de la DApp — Bio-Gov Digital Twins

> **Projet :** Bio-Gov — Gestion décentralisée des équipements médicaux  
> **Stack :** React · TypeScript · Material UI · Spring Boot · Hardhat · Solidity · IPFS

---

## 📋 Table des matières

1. [Présentation du projet](#-présentation-du-projet)
2. [Architecture globale](#-architecture-globale)
3. [Rôles et permissions](#-rôles-et-permissions)
4. [Prérequis et configuration](#-prérequis-et-configuration)
5. [Lancer l'application](#-lancer-lapplication)
6. [Démo 1 — Connexion Wallet (MetaMask)](#-démo-1--connexion-wallet-metamask)
7. [Démo 2 — Dashboard (Tableau de bord)](#-démo-2--dashboard-tableau-de-bord)
8. [Démo 3 — Équipements médicaux (NFT)](#-démo-3--équipements-médicaux-nft)
9. [Démo 4 — Cycle de vie d'un ticket de maintenance](#-démo-4--cycle-de-vie-dun-ticket-de-maintenance)
10. [Démo 5 — Certifications (SBT)](#-démo-5--certifications-sbt)
11. [Démo 6 — Registre Firmware](#-démo-6--registre-firmware)
12. [Démo 7 — Dashboard d'Audit National](#-démo-7--dashboard-daudit-national)
13. [Smart Contracts expliqués](#-smart-contracts-expliqués)
14. [Variables d'environnement](#-variables-denvironnement)
15. [Questions fréquentes (FAQ)](#-questions-fréquentes-faq)

---

## 🌐 Présentation du projet

**Bio-Gov Digital Twins** est une DApp (Application Décentralisée) qui permet de gérer le cycle de vie complet des équipements médicaux (IRM, scanners, etc.) via la blockchain.

Chaque équipement est représenté par un **NFT** (token non-fongible) sur la blockchain. Les interventions de maintenance, les certifications de techniciens, et les preuves de firmware sont enregistrées de manière immuable et transparente.

### Fonctionnalités principales

| Fonctionnalité | Description |
|---|---|
| 🏥 Équipements NFT | Chaque appareil médical est tokenisé sur la blockchain |
| 🎫 Tickets de maintenance | Cycle complet : déclaration → assignation → intervention → validation |
| 🏅 Certifications SBT | Tokens non-transférables pour certifier les techniciens |
| 🔐 Preuves firmware | Empreinte cryptographique du firmware de chaque appareil |
| 📊 Audit national | Tableau de bord en temps réel pour les auditeurs d'état |
| ⚡ Alertes live | Alertes firmware en temps réel via WebSocket (STOMP) |

---

## 🏗 Architecture globale

```
┌─────────────────────────────────────────────────┐
│                  FRONTEND (React)                │
│  Dashboard | Equipment | TicketFlow             │
│  Certification | FirmwareRegistry | AuditDashboard│
└──────────────┬──────────────────────────────────┘
               │ HTTP / REST + WebSocket
┌──────────────▼──────────────────────────────────┐
│              BACKEND (Spring Boot)               │
│  API REST (port 8080) + STOMP WebSocket         │
│  Indexation des événements on-chain             │
└──────────────┬──────────────────────────────────┘
               │ ethers.js / JSON-RPC
┌──────────────▼──────────────────────────────────┐
│           BLOCKCHAIN (Hardhat / EVM)             │
│  EquipmentNFT, MaintenanceController,           │
│  CertificationSBT, FirmwareProofRegistry,       │
│  PaymentEscrow, BioGovAccessControl             │
└─────────────────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────┐
│              IPFS (Pinata Gateway)               │
│  Métadonnées NFT + fichiers de rapport           │
└─────────────────────────────────────────────────┘
```

---

## 👥 Rôles et permissions

La DApp utilise un système de contrôle d'accès basé sur des rôles définis dans le contrat `BioGovAccessControl.sol`.

| Rôle | Description | Permissions |
|---|---|---|
| `RADIOLOGIST_ROLE` | Radiologue | Déclarer une panne (créer un ticket) |
| `BIO_ENGINEER_ROLE` | Ingénieur biomédical | Assigner les techniciens, valider les interventions |
| `TECHNICIAN_ROLE` | Technicien de maintenance | Soumettre un rapport d'intervention |
| `MANUFACTURER_ROLE` | Fabricant | Créer des NFT équipements, minter des SBT, enregistrer firmware |
| `STATE_AUDITOR_ROLE` | Auditeur d'État | Voir les KPIs nationaux, alertes live |

> **Note :** Un wallet peut avoir plusieurs rôles.

---

## ⚙️ Prérequis et configuration

### Logiciels requis

- [Node.js](https://nodejs.org/) ≥ 18
- [MetaMask](https://metamask.io/) installé dans le navigateur
- [Java JDK 17+](https://adoptium.net/) (pour le backend Spring Boot)
- [Docker](https://www.docker.com/) (optionnel, pour docker-compose)

### Configuration des variables d'environnement

Créer le fichier `frontend/.env` à partir du modèle :

```bash
cp frontend/.env.example frontend/.env
```

Puis remplir les valeurs :

```env
REACT_APP_API_URL=http://localhost:8080/api
REACT_APP_WS_URL=http://localhost:8080/api/ws
REACT_APP_MAINTENANCE_CONTROLLER=0xADRESSE_CONTRAT_ICI
REACT_APP_CERTIFICATION_SBT=0xADRESSE_CONTRAT_ICI
REACT_APP_FIRMWARE_REGISTRY=0xADRESSE_CONTRAT_ICI
REACT_APP_EQUIPMENT_NFT=0xADRESSE_CONTRAT_ICI
REACT_APP_IPFS_GATEWAY=https://gateway.pinata.cloud/ipfs/
```

> Les adresses des contrats sont disponibles après le déploiement avec Hardhat.

---

## 🚀 Lancer l'application

### Option 1 — Démarrage complet avec Docker Compose

```bash
cd "degital twins"
docker compose up --build
```

### Option 2 — Démarrage manuel (étape par étape)

**1. Déployer les smart contracts**

```bash
cd blockchain
npm install
npx hardhat node                        # Lancer un nœud local
npx hardhat run scripts/deploy.ts --network localhost
```

Copier les adresses affichées dans `frontend/.env`.

**2. Lancer le backend**

```bash
cd backend
mvn spring-boot:run
# ou
./mvnw spring-boot:run
```

Le backend écoute sur : `http://localhost:8080`

**3. Lancer le frontend**

```bash
cd frontend
npm install
npm start
```

Le frontend s'ouvre sur : `http://localhost:3000`

---

## 🔑 Démo 1 — Connexion Wallet (MetaMask)

### Description

La DApp utilise MetaMask comme portefeuille d'authentification. Aucun login/mot de passe n'est nécessaire.

### Étapes

1. Ouvrir `http://localhost:3000` dans le navigateur
2. Cliquer sur **"Connect Wallet"** dans la barre de navigation
3. MetaMask s'ouvre → Sélectionner le compte désiré → **"Connexion"**
4. Le compte connecté apparaît dans la navbar avec son adresse tronquée
5. Le backend génère un **JWT** signé par le wallet → utilisé pour les appels API

### Ce qui se passe côté blockchain

```
Wallet → signMessage() → Backend vérifie la signature → JWT retourné
```

> Si le wallet n'est pas connecté, le Dashboard affiche :  
> _"Connect your wallet to access the Bio-Gov dashboard."_

---

## 📊 Démo 2 — Dashboard (Tableau de bord)

**Route :** `/`  
**Accessible à :** tous les rôles connectés

### Description

La page d'accueil affiche un résumé adapté au rôle de l'utilisateur.

### Ce qui s'affiche

#### Pour les `STATE_AUDITOR_ROLE` (KPIs nationaux)

| Carte | Valeur | Icône |
|---|---|---|
| Open Tickets | Nombre de tickets ouverts | 🟡 |
| Closed Tickets | Tickets clôturés | 🟢 |
| Rejected | Tickets rejetés | 🔴 |
| Total Tickets | Total général | 🔵 |

#### Pour tous les rôles — File des tickets ouverts

Liste des tickets `OPEN` avec :
- Numéro du ticket
- ID de l'équipement concerné
- Adresse du radiologue déclarant

### Démonstration rapide

1. Connecter le wallet
2. Observer les cartes KPI (si rôle `STATE_AUDITOR_ROLE`)
3. Observer la liste des tickets ouverts → Un ticket créé via le flow apparaît ici

---

## 🏥 Démo 3 — Équipements médicaux (NFT)

**Route :** `/equipment`  
**Accessible à :** tous les rôles connectés

### Description

Catalogue de tous les équipements médicaux tokenisés. Chaque ligne correspond à un NFT `EquipmentNFT`.

### Colonnes du tableau

| Colonne | Description |
|---|---|
| Token ID | Identifiant unique du NFT sur la blockchain |
| Model | Modèle de l'appareil (ex: Siemens MAGNETOM) |
| Serial Number | Numéro de série de l'équipement |
| Location | Hôpital / service où se trouve l'appareil |
| Status | `Active` (vert) ou `Decommissioned` (rouge) |
| IPFS | Lien vers les métadonnées complètes sur IPFS |

### Fonctionnalités démontrables

#### Recherche / Filtrage

1. Taper dans la barre de recherche (ex: `MRI`, `Alger`, `SN-001`)
2. La liste se filtre instantanément par **modèle**, **numéro de série**, ou **localisation**

#### Détail d'un équipement

1. Cliquer sur n'importe quelle ligne du tableau
2. Un **panneau latéral (Drawer)** s'ouvre à droite avec :
   - Modèle, numéro de série, localisation, statut
   - **Historique de maintenance** : liste de tous les tickets liés à cet équipement avec date et statut

#### Lien IPFS

- Cliquer sur l'icône 🔗 dans la colonne IPFS
- S'ouvre dans un nouvel onglet sur la passerelle Pinata
- Affiche le JSON de métadonnées du NFT (modèle, image, attributs)

---

## 🎫 Démo 4 — Cycle de vie d'un ticket de maintenance

**Route :** `/tickets`  
**Accessible à :** selon l'étape (rôles différents par étape)

### Description

C'est **le flux principal** de la DApp. Il modélise le processus officiel de maintenance d'un équipement médical en 4 étapes on-chain.

```
Étape 1         Étape 2              Étape 3               Étape 4
Declare Fault → Assign Technician → Submit Intervention → Validate
(Radiologue)    (Bio-Ingénieur)    (Technicien)          (Bio-Ingénieur)
```

---

### ▶️ Étape 1 — Declare Fault (Déclaration de panne)

**Rôle requis :** `RADIOLOGIST_ROLE`

**Procédure :**
1. Entrer l'**Equipment Token ID** (ex: `3`)
2. Cliquer sur **"Upload Fault Documentation"** → sélectionner un fichier PDF/image de la panne
3. Cliquer sur **"Create Ticket"**

**Ce qui se passe :**
```
Fichier → envoyé au backend → uploadé sur IPFS → CID retourné
CID + TokenID → transaction signée MetaMask → contrat MaintenanceController.createTicket()
Hash de transaction affiché en bas de page
```

---

### ▶️ Étape 2 — Assign Technician (Assignation du technicien)

**Rôle requis :** `BIO_ENGINEER_ROLE`

**Procédure :**
1. Entrer le **Ticket ID** (récupéré depuis le dashboard ou les logs)
2. Entrer l'**adresse wallet du technicien** certifié (`0x...`)
3. Cliquer sur **"Assign Technician"**

**Ce qui se passe :**
```
→ transaction MetaMask → MaintenanceController.assignTechnician(ticketId, technicianAddress)
→ Le contrat vérifie que le technicien possède un SBT valide (CertificationSBT)
→ Ticket passe en statut ASSIGNED
```

---

### ▶️ Étape 3 — Submit Intervention (Soumission du rapport)

**Rôle requis :** `TECHNICIAN_ROLE`

**Procédure :**
1. Entrer le **Ticket ID**
2. Cliquer sur **"Upload Intervention Report"** → sélectionner le rapport PDF
3. Cliquer sur **"Sign & Submit Report"**

**Ce qui se passe :**
```
Rapport PDF → IPFS → CID
→ transaction MetaMask → MaintenanceController.submitIntervention(ticketId, ipfsCid)
→ Ticket passe en statut PENDING_VALIDATION
```

---

### ▶️ Étape 4 — Validate (Validation et paiement)

**Rôle requis :** `BIO_ENGINEER_ROLE`

**Procédure :**
1. Entrer le **Ticket ID**
2. Cliquer sur **"Validate & Release Payment"**

**Ce qui se passe :**
```
→ transaction MetaMask → MaintenanceController.validateIntervention(ticketId)
→ Ticket passe en statut CLOSED
→ PaymentEscrow libère automatiquement le paiement en ETH au technicien
```

---

## 🏅 Démo 5 — Certifications (SBT)

**Route :** `/certifications`  
**Accessible à :** `MANUFACTURER_ROLE` uniquement

### Description

Les **Soul Bound Tokens (SBT)** sont des NFTs **non-transférables** qui certifient qu'un technicien est accrédité par un fabricant pour un type d'équipement précis.

### Minter un nouveau SBT de certification

**Procédure :**
1. Remplir le formulaire :
   - **Technician Wallet Address** : adresse du technicien (ex: `0xAbCd...`)
   - **Manufacturer** : nom du fabricant (ex: `Siemens`, `Philips`)
   - **Specialization** : domaine de compétence (ex: `MRI`, `CT Scanner`, `Ultrasound`)
   - **Expiry Date** : date d'expiration de la certification
2. Cliquer sur **"Mint SBT"**

**Ce qui se passe :**
```
→ transaction MetaMask → CertificationSBT.mintSBT(technicianAddress, certData)
→ Le SBT est envoyé dans le wallet du technicien (non-transférable)
→ Token ID généré → utilisé pour la révocation
```

### Révoquer une certification

**Procédure :**
1. Entrer le **SBT Token ID** à révoquer
2. Cliquer sur **"Revoke SBT"** (bouton rouge)

**Ce qui se passe :**
```
→ transaction MetaMask → CertificationSBT.revokeSBT(tokenId)
→ Le champ isRevoked du certificat passe à true
→ Le technicien ne peut plus être assigné à un ticket
```

---

## 🔐 Démo 6 — Registre Firmware

**Route :** `/firmware`  
**Accessible à :** `MANUFACTURER_ROLE` uniquement

### Description

Le fabricant enregistre l'empreinte cryptographique (**hash keccak256**) du firmware officiel de chaque équipement. N'importe qui peut ensuite vérifier si un appareil tourne sur le bon firmware.

### Enregistrer un firmware officiel

**Procédure :**
1. Dans le panneau gauche :
   - **Equipment Token ID** : ex `5`
   - **Firmware Version** : ex `3.2.1`
   - **Firmware Hash** : valeur brute ou SHA-256 → hashée automatiquement en keccak256
2. Cliquer sur **"Register Firmware"**

**Ce qui se passe :**
```
firmwareHash → ethers.keccak256(ethers.toUtf8Bytes(firmwareHash))
→ transaction MetaMask → FirmwareProofRegistry.registerFirmware(equipmentId, hashBytes, version)
→ Hash enregistré on-chain de façon immuable
```

### Vérifier l'intégrité du firmware

**Procédure :**
1. Dans le panneau droit :
   - **Equipment Token ID** : ID de l'équipement à contrôler
   - **Current Firmware Hash** : hash issu de l'appareil physique
2. Cliquer sur **"Verify Integrity"**

**Résultats possibles :**

| Résultat | Signification |
|---|---|
| ✅ `FIRMWARE MATCHES — Integrity Verified` | Le firmware est authentique |
| ❌ `MISMATCH — Possible Tampering!` | Firmware altéré ou non-officiel détecté |

> **Note :** Cette vérification est en lecture seule (`staticCall`) — pas de transaction, pas de frais de gas.

---

## 📈 Démo 7 — Dashboard d'Audit National

**Route :** `/audit`  
**Accessible à :** `STATE_AUDITOR_ROLE` uniquement

### Description

Tableau de bord de supervision nationale, en lecture seule. Inclut des graphiques interactifs et des alertes en temps réel via WebSocket.

### Graphiques disponibles

#### Diagramme en barres — Tickets par statut

Affiche le nombre de tickets dans chaque statut :
- `Open` (ouverts)
- `Closed` (clôturés)
- `Rejected` (rejetés)
- `Total`

#### Diagramme circulaire (pie chart) — Distribution des statuts

Vue proportionnelle de la répartition des tickets.

### Alertes live (WebSocket)

La page se connecte automatiquement au WebSocket STOMP du backend sur le topic `/topic/alerts`.

| Type d'alerte | Couleur | Signification |
|---|---|---|
| `FIRMWARE_VIOLATION` | 🔴 Rouge | Firmware non-officiel détecté sur un équipement |
| Autres | 🔵 Bleu | Événements on-chain importants |

Chaque alerte affiche :
- Type d'alerte (badge coloré)
- Message descriptif
- Hash de la transaction blockchain concernée
- Heure de réception

> S'il n'y a pas d'alertes actives, le message `"No live alerts — all systems nominal."` est affiché.

---

## 📄 Smart Contracts expliqués

| Contrat | Description |
|---|---|
| `BioGovAccessControl.sol` | Gestion des rôles (RBAC) pour toute la plateforme |
| `EquipmentNFT.sol` | Tokenisation des équipements médicaux (ERC-721) |
| `MaintenanceController.sol` | Gestion du cycle de vie complet des tickets |
| `CertificationSBT.sol` | Tokens de certification non-transférables (Soul Bound) |
| `FirmwareProofRegistry.sol` | Registre immuable des empreintes firmware |
| `PaymentEscrow.sol` | Paiement automatique au technicien après validation |

### Flux de transactions type

```
Radiologue                Bio-Ingénieur          Technicien
    │                          │                      │
    │── createTicket() ────────►│                      │
    │                          │── assignTechnician() ►│
    │                          │                      │── submitIntervention()
    │                          │◄──────────────────────│
    │                          │── validateIntervention() ──► PaymentEscrow.release()
```

---

## 🔧 Variables d'environnement

| Variable | Valeur par défaut | Description |
|---|---|---|
| `REACT_APP_API_URL` | `http://localhost:8080/api` | URL de l'API REST backend |
| `REACT_APP_WS_URL` | `http://localhost:8080/api/ws` | Endpoint WebSocket STOMP |
| `REACT_APP_MAINTENANCE_CONTROLLER` | — | Adresse du contrat MaintenanceController |
| `REACT_APP_CERTIFICATION_SBT` | — | Adresse du contrat CertificationSBT |
| `REACT_APP_FIRMWARE_REGISTRY` | — | Adresse du contrat FirmwareProofRegistry |
| `REACT_APP_EQUIPMENT_NFT` | — | Adresse du contrat EquipmentNFT |
| `REACT_APP_IPFS_GATEWAY` | `https://gateway.pinata.cloud/ipfs/` | Passerelle IPFS pour les métadonnées |

---

## ❓ Questions fréquentes (FAQ)

**Q : MetaMask demande d'approuver chaque transaction, est-ce normal ?**  
> Oui. Chaque écriture sur la blockchain (create ticket, assign, validate…) est une transaction Ethereum qui nécessite votre signature et consomme du gas.

**Q : Je vois "Access denied — ROLE required", que faire ?**  
> Votre wallet n'a pas le rôle nécessaire pour cette page. Demandez à l'administrateur d'assigner le bon rôle via `BioGovAccessControl`.

**Q : La vérification firmware ne coûte rien ?**  
> Exact. La vérification utilise un `staticCall` — c'est une lecture seule, sans transaction, sans gas.

**Q : Les fichiers IPFS sont-ils publics ?**  
> Oui, les métadonnées des équipements (modèle, image, attributs) sont publiques. Les rapports d'intervention sont aussi stockés sur IPFS avec leur CID enregistré on-chain.

**Q : Que se passe-t-il si le technicien n'a pas de SBT valide ?**  
> Le contrat `MaintenanceController` rejette automatiquement la transaction `assignTechnician`. Le technicien doit d'abord obtenir une certification SBT via un fabricant.

**Q : Comment récupérer l'ID d'un ticket après sa création ?**  
> L'ID est émis dans les logs de l'événement `TicketCreated` de la transaction. Il est aussi indexé par le backend et visible dans le Dashboard sous "Open Tickets".

---

*Documentation générée le 13 avril 2026 — Bio-Gov Digital Twins v1.0*
