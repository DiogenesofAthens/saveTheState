# Save the State — Parcel Covenant Registry

A full-stack proof-of-concept land covenant registry for county government. It is built to record parcels and covenants on a blockchain, so no one can alter them and anyone can check them without a central authority. The live demo at https://save-the-state.vercel.app doesn't connect to the blockchain; its records are kept in a database.

---

## Overview

This system provides:

- A **web-based registry** of 50 Marin County, CA parcels with associated land-use covenants
- An **interactive map** showing parcel status at a glance
- An **audit trail** for every change to every record
- A **self-guided demo mode** for county officials

---

## System Requirements

Before you begin, your IT department will need to install the following free tools. Each link goes to the official installer:

| Tool | Version | Purpose |
|------|---------|---------|
| [Node.js](https://nodejs.org) | 20 or newer | Runs the API server and frontend |
| [Git](https://git-scm.com) | Any recent | Downloads the code |

To verify Node.js is installed, open a terminal and run:
```
node --version
```
You should see something like `v20.x.x`.

---

## Project Structure

```
saveTheState/
├── contracts/     Smart contract code (runs on local test network)
├── backend/       API server + database
├── frontend/      Web application
└── README.md      This file
```

---

## Setup Instructions

**Step 1 — Install all dependencies**

Open a terminal, navigate to this folder, and run the following commands one at a time:

```bash
cd contracts
npm install

cd ../backend
npm install

cd ../frontend
npm install
```

---

**Step 2 — Configure the backend**

```bash
cd backend
cp .env.example .env
```

The default `.env` file is pre-configured for local development. No changes are needed to run the demo. For production deployment, replace the `DEPLOYER_PRIVATE_KEY` with a securely generated key and update `HARDHAT_NODE_URL` to point to your network.

---

**Step 3 — Start the local test network**

This starts a local simulation of the distributed ledger on your computer. Open a **new terminal window** and keep it running:

```bash
cd contracts
npx hardhat node
```

You should see output like:
```
Started HTTP and WebSocket JSON-RPC server at http://127.0.0.1:8545/
Account #0: 0xf39Fd6e51... (10000 ETH)
...
```

> **Note:** This terminal window must stay open while using the application. The test network is local — nothing is transmitted to the internet.

---

**Step 4 — Deploy the registry contract**

In a **second terminal window**:

```bash
cd contracts
npm run deploy:local
```

You should see:
```
Deploying CovenantRegistry with account: 0xf39Fd6e51...
CovenantRegistry deployed to: 0x5FbDB...
Contract info written to backend/contract-address.json
```

---

**Step 5 — Seed the database**

This step populates the registry with 50 Marin County parcels and pre-recorded covenants:

```bash
cd backend
npm run seed
```

Expected output:
```
Connected to chain: http://127.0.0.1:8545
Minting parcels on-chain...
✓✓✓✓✓ (50 parcels)
Seeding covenants...
✓✓✓✓✓ (21 covenants)
Seed complete!
```

---

**Step 6 — Start the API server**

In a **third terminal window**:

```bash
cd backend
npm start
```

You should see:
```
Save the State API running on http://localhost:3001
Chain connected: true
```

---

**Step 7 — Start the web application**

In a **fourth terminal window**:

```bash
cd frontend
npm run dev
```

Then open your web browser and go to: **http://localhost:5173**

---

## Demo Walkthrough (5 Steps)

The following walkthrough is designed for county officials. Enable **Demo Mode** using the toggle in the top-right navigation bar to see step-by-step guidance overlaid on the application.

### Step 1 — Search for a Parcel

Click the search bar in the upper-left of the map. Type a parcel number (APN) or street address:
- Try: `154-210-01` (San Rafael commercial parcel)
- Try: `Sausalito` (shows all Sausalito parcels)
- Try: `Housing Density` (shows parcels with that covenant type)

### Step 2 — View a Parcel on the Map

Each dot on the map represents a registered parcel:
- **Gray** = No covenants recorded
- **Blue** = Has active covenants
- **Amber** = Has a covenant flagged for administrative review

Click any dot to open the parcel record panel on the right side of the screen.

### Step 3 — Review Existing Covenants

The right-side panel shows all recorded covenants for the selected parcel. Each card displays:
- The covenant type and legal category
- The plain-English summary of the obligation
- The legal code reference (e.g., CA Gov Code §65583)
- The date recorded and a cryptographic fingerprint
- "Under Review" badge for flagged items

### Step 4 — Submit, Approve and Record a Covenant

Click the **"Submit Covenant"** button in the parcel panel. The submission form is on the left and the review queue is on the right.

1. **Submit.** Choose a **Covenant Type** and write a **Plain-English Summary**. The **Legal Reference** and the attached document are optional. Click **"Submit for Clerk Review"**.
2. **Review.** The submission appears in the review queue. Acting as the clerk, click **"Approve"** or **"Reject"**.
3. **Record.** Once it's approved, click **"Record to Secure Registry"**. The confirmation shows the document's fingerprint and the time it was recorded. When a blockchain is connected, it also shows the transaction hash and block number.

### Step 5 — Examine the Audit Trail

Click **"View Audit Trail"** at the bottom of the parcel panel. This screen shows the parcel's history, newest first:
- When the parcel was registered
- Each submission, and whether it was approved or rejected
- Each covenant that was recorded or deactivated

When a blockchain is connected, registrations and covenants also show a block number and the address that recorded them. Those entries come from the contract's event log, which can't be edited afterward. In the live demo, the whole timeline is kept in a database, so it doesn't have that protection.

---

## Deploying to Base Sepolia Testnet (Optional)

For a public-facing demo accessible from any browser without running a local network:

1. Create a wallet and fund it with testnet ETH from the [Base Sepolia faucet](https://docs.base.org/docs/tools/network-faucets/)
2. In `backend/.env`, set:
   ```
   DEPLOYER_PRIVATE_KEY=0xYOUR_PRIVATE_KEY
   HARDHAT_NODE_URL=https://sepolia.base.org
   ```
3. Deploy the contract:
   ```bash
   cd contracts
   npm run deploy:baseSepolia
   ```
4. Run the seed script and start the API server as above
5. Audit trail links will point to the live [Base Sepolia block explorer](https://sepolia.basescan.org)

---

## API Reference

The API server runs on `http://localhost:3001`. All endpoints return JSON.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/parcels` | List all 50 parcels with covenant counts |
| GET | `/api/parcels/:apn` | Full parcel record with all covenants |
| GET | `/api/parcels/search?q=` | Search by APN, address, or covenant type |
| GET | `/api/parcels/:apn/submissions` | List a parcel's covenant submissions |
| POST | `/api/parcels/:apn/submissions` | Submit a covenant for review |
| POST | `/api/parcels/:apn/submissions/:id/review` | Approve or reject a submission |
| POST | `/api/parcels/:apn/submissions/:id/record` | Record an approved submission |
| GET | `/api/parcels/:apn/export.pdf` | Download a parcel's record as a PDF |
| POST | `/api/parcels/:apn/covenant` | Record a covenant directly, without review |
| GET | `/api/audit/:apn` | Full audit trail for a parcel |
| GET | `/api/health` | System status and connectivity check |

---

## Frequently Asked Questions

**Q: Do I need internet access to run this demo?**
No. Everything runs on your local computer. The test network, database, API server, and web application are all local.

**Q: Is any data transmitted to Anthropic, Google, or other third parties?**
No. The map tiles load from OpenStreetMap (an open public service) and Google Fonts loads the Inter typeface. All parcel and covenant data stays on your machine.

**Q: What does "cryptographically secured" mean?**
Every covenant is run through a mathematical function that produces a unique fingerprint (hash). If anyone tries to alter the record — even by one character — the fingerprint changes, immediately revealing the tampering. The system is also built to record it on a blockchain, which no single party controls.

**Q: Can a covenant be deleted?**
No. This is the core value proposition. Covenants can be *deactivated* (marked as no longer in force), but the original record — including who recorded it and when — stays in the audit trail. On a connected blockchain, that history can't be changed; in the live demo, it's kept in a database.

**Q: Who can add covenants in this system?**
In this prototype, the registry owner account (the county) can add covenants from the web interface. The smart contract supports a granular authorization system where specific addresses can be granted or revoked recording privileges.

---

## Support

For technical support during the evaluation period, contact the Save the State team. For issues with Node.js installation, refer to [nodejs.org/en/download](https://nodejs.org/en/download/).
