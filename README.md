# 🛡️ FreightShield

**Active Enterprise Defense, Zero-Trust Access Governance & Agentic Threat Triage Platform**

> 🏆 **1st Place Winner — CRIMEATHON '26** (24-Hour National Level Cybersecurity Hackathon organized by the Department of Research & Innovation and Sentrix Cyber Club at SIMATS Engineering)

---

## 📌 Overview

**FreightShield** is an active, end-to-end security governance and incident response command center built to defend B2B enterprise and logistics operations against insider threats, unauthorized API tampering, bulk data exfiltration, and siloed breach notifications.

Rather than relying on passive perimeter blocklists, FreightShield bridges **real-time SIEM telemetry** with **preventive identity governance**, **autonomous multi-agent alert triage**, and **tamper-evident cryptographic audit controls**.

---

## ✨ Core Capabilities

### 1. 🔐 Custom Hybrid Encryption & Secrets Vault
* Protects sensitive payload streams in transit and secures critical records, API keys, and immutable audit trails at rest against unauthorized access or tampering.
* Built around a modular, zero-trust cryptographic envelope designed for high-throughput enterprise workflows without exposing master keys to client layers.

### 2. 🤖 5 Autonomous AI Defense Agents
* **Multi-Agent Investigation Pipeline:** Orchestrates sequential evidence collection, multi-host anomaly correlation, and structured response advisories directly from live telemetry.
* **Agentic AI Mail Ambassador:** Autonomously inspects incoming operational and vendor security notices, classifies threat sensitivity (`Low` / `Medium` / `High`), and escalates critical breach warnings directly to IT Security and leadership—eliminating cross-department communication silos.

### 3. 🛡️ Three-Tier RBAC & Zero-Trust Identity Governance
* **Three Distinct Access Portals:** Strict role separation across **Admin**, **User**, and **Vendor** workspaces.
* **Hardened Authentication:** Secured with Google OAuth (ID-token verification), TOTP Multi-Factor Authentication (MFA), OTP verification, HTTP-only JWT sessions, and CSRF protection.
* **Instant Offboarding Sync:** Automatically revokes active sessions and kiosk credentials the moment an employee or contractor status changes.

### 4. 📊 Export Quota Guard & Multi-Party Approval Locks
* **Real-Time Quota Enforcement:** Monitors data export volumes against rolling thresholds, halting bulk exfiltration spikes before sensitive credentials or records leave the network.
* **Cryptographic Approval Workflows:** Blocks unauthorized API modifications to sensitive payout or vendor records unless multi-role sign-off is verified and logged.

### 5. 🧱 Hardened SIEM Telemetry & Active Response
* Integrates open-source **Wazuh SIEM/XDR** telemetry with automated active-response firewall rules to detect anomalous behavior and neutralize threats in real time.

---

## 🏗️ System Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                     THREE-TIER ROLE PORTALS (React + Vite)              │
│         [ Admin Command UI ]   [ Staff Portal ]   [ Vendor Portal ]     │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ HTTPS / Google OAuth + MFA + CSRF
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   FREIGHTSHIELD POLICY ENGINE (FastAPI)                 │
│  • Zero-Trust RBAC & HR Sync      • Export Quota & Billing Guard        │
│  • Multi-Role Approval Locks      • Hybrid Encryption & Key Vault       │
└───────────────┬─────────────────────────────────────────┬───────────────┘
                │                                         │
                ▼                                         ▼
┌───────────────────────────────┐         ┌───────────────────────────────┐
│   5 AUTONOMOUS AI AGENTS      │         │   WAZUH SIEM & ACTIVE DEFENSE │
│  • Alert Investigator         │◄───────►│  • Real-Time Event Indexing   │
│  • Threat Correlator          │         │  • Automated Firewall Rules   │
│  • Response Advisor           │         │  • Immutable Audit Ledger     │
│  • Agentic Mail Ambassador    │         └───────────────────────────────┘
└───────────────────────────────┘

```

---

## 🛠️ Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS |
| **Backend & API** | Python, FastAPI, Pydantic, SQLite / PostgreSQL |
| **Security & Auth** | Google Identity Services (OAuth 2.0), TOTP MFA, HTTP-Only JWT, CSRF, Custom Hybrid Encryption |
| **AI & Orchestration** | Multi-Agent Workflows, LLM Triage & Structured Threat Correlation |
| **SIEM & Telemetry** | Wazuh Manager & Indexer, Automated Active-Response Firewall Scripts |

---

## 🚀 Quick Start (Local Development)

### Prerequisites

* **Python 3.10+**
* **Node.js 18+** & `npm`
* Access to a **Wazuh Manager / Indexer** instance (optional for local UI/API testing)

### 1. Clone the Repository

```bash
git clone [https://github.com/adithyanm1982-gif/FreightShield.git](https://github.com/adithyanm1982-gif/FreightShield.git)
cd FreightShield

```

### 2. Backend Setup (`FastAPI`)

```bash
cd backend
python -m venv .venv

# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
# Linux / macOS
# source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env

```

Configure the required keys in `backend/.env`:

```env
AUTH_JWT_SECRET=<your-generated-64-char-hex-secret>
GOOGLE_CLIENT_ID=<your-google-oauth-web-client-id>
FREIGHTSHIELD_VAULT_MASTER_KEY=<your-generated-32-byte-key>

```

Provision your initial Admin account and start the API server:

```bash
python -m app.cli create-admin your-email@example.com
uvicorn app.main:app --reload --port 8000

```

### 3. Frontend Setup (`React + Vite`)

Open a second terminal in the project root:

```bash
cd frontend
npm install
cp .env.example .env

```

Add your matching Google OAuth Client ID to `frontend/.env`:

```env
VITE_GOOGLE_CLIENT_ID=<your-google-oauth-web-client-id>

```

Start the frontend development server:

```bash
npm run dev

```

Open `http://localhost:8080` (or the Vite URL shown in your terminal) in Chrome or Edge.

---

## 🔒 Security & IP Notice

To preserve operational integrity and intellectual property, proprietary cryptographic constants, production environment secrets, and environment-specific firewall rules are excluded from this repository. Always generate fresh `AUTH_JWT_SECRET` and `FREIGHTSHIELD_VAULT_MASTER_KEY` values before deployment.

---

## 🏆 Recognition

* **1st Place — CRIMEATHON '26** (24-Hour National Level Cybersecurity Hackathon, SIMATS Engineering)
* Engineered by **Adithya N M** & **Team FORENSIQ**

---

## 📄 License

This project is made available only for educational, research, and project purposes. All rights to the original work remain with the authors.
