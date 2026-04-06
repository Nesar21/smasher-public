# 🛡️ Smasher — Enterprise AI-Powered Code Security Scanner 

**Live Platform (Vercel):** [https://smasher.vercel.app/](https://smasher.vercel.app/)

*Disclaimer: This repository acts as a public architectural portfolio and DevSecOps proof-of-concept. Due to the proprietary nature of the scanning orchestration, AI pipelines, and VS Code extension logic, the source code has been omitted. What follows is a comprehensive technical breakdown of the system architecture, security hardening, and product strategy behind Smasher.*

---

## 📸 1. Visual Walkthrough & Gallery
*(Visualizing the End-to-End Application Flow)*

### Application Dashboard & Upload Flow
![Dashboard](images/Screenshot%202026-04-06%20at%2013.23.46.png)
<br>
![Upload Workflow](images/Screenshot%202026-04-06%20at%2013.24.41.png)

### Real-Time AI Scanning & The "Freemium Gate"
As code is scanned, vulnerabilities are triaged dynamically. Free users hit the "Gate", seeing only the most critical vulnerabilities while the rest are masked.
![Scan Progress](images/Screenshot%202026-04-06%20at%2013.25.02.png)
<br>
![Vulnerability Report](images/Screenshot%202026-04-06%20at%2013.25.30.png)
<br>
![Masked Gate](images/Screenshot%202026-04-06%20at%2013.25.44.png)

### Bring Your Own Key (BYOK) AI Engine
The true power of Smasher V4 is the zero-knowledge BYOK system. Users configure their own LLM providers (OpenAI, Anthropic, Google) securely to power AI fixes.
![BYOK Modal](images/Screenshot%202026-04-06%20at%2013.25.53.png)
<br>
![AI Fix Generation](images/Screenshot%202026-04-06%20at%2013.27.57.png)

### Smasher VS Code Extension 
Taking security directly to the IDE with inline micro-scans and "Magic Fixes" via BYOK compute.
![VS Code Extension](images/Screenshot%202026-04-06%20at%2013.30.32.png)

### AWS Infrastructure Setup
![AWS EC2](images/Screenshot%202026-04-06%20at%2014.00.39.png)
<br>
![AWS Amplify](images/Screenshot%202026-04-06%20at%2014.00.54.png)

---

## ☁️ 2. End-to-End AWS Deployment & Security Architecture

### Executive Summary
This report details the successful architecture, deployment, and secure teardown of the Smasher application on Amazon Web Services (AWS). To generate verifiable proof of cloud proficiency for job interviews while maintaining a strict $0.00 billing footprint, the application was modeled using a decoupled Full-Stack architecture. The frontend was deployed via **AWS Amplify** (and tested via Vercel), the backend via **AWS EC2**, and the database via **Supabase**.

### Infrastructure Architecture
The stack was deployed as a distributed, decoupled system:

- **Frontend (AWS Amplify / Vercel):** 
  - **Framework:** Next.js (App Router, Server-Side Rendered)
  - **CI/CD:** Automated Webhook pipelines triggered directly from the `main` branch of the private GitHub repository.
  - **Environment Variables:** Build-time variables (`NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`) were securely injected into the deployment console to prevent hardcoding secrets in the repository.

- **Backend (AWS EC2):**
  - **Compute:** EC2 `t2.micro` instance running Ubuntu 24.04 (AWS Free Tier eligible).
  - **Core Technology:** Python / FastAPI.
  - **Containerization:** Deployed using `docker-compose`, launching a multi-container environment containing:
    - The Smasher FastAPI execution layer.
    - An isolated **Trivy** container (pinned securely to `v0.50.1`).
    - An isolated **Semgrep** container.
  - **Database / Auth:** Connected securely via the Supabase Python SDK using both standard JWT tokens and the administrative Service Role key for elevated operational privileges.

### High-Level Security Configurations & DevSecOps
A "security-first" approach was strictly maintained throughout the deployment lifecycle:

- **Network Security & Firewall rules (AWS Security Groups):**
  - **Principle of Least Privilege:** SSH (Port 22) access was configured to strictly block the public internet (`0.0.0.0/0`), whitelisting **only** the orchestrator's specific IP address.
  - **API Traffic:** Custom TCP Port 8000 was opened to route HTTP traffic specifically for the FastAPI layer, ensuring unrelated ports were dropped by the AWS firewall.
- **Secure Secrets & Credentials Management:**
  - **Zero Hardcoded Secrets:** Used strict `.env` file separation for backend keys mapping to Pydantic's `BaseSettings`.
  - **Ephemeral GitHub Access:** Rather than configuring long-lived SSH keys, a short-lived **GitHub Personal Access Token (PAT)** was generated scoped explicitly to the private repository. 
- **Application Security (AppSec):**
  - **CORS Hardening:** Configured with a strict `CORS_ORIGINS` allowlist that authorized **only** the deployed frontend URL, completely blocking unauthorized cross-origin requests.
  - **Vulnerability Checks:** Addressed the `ERR_CONNECTION_REFUSED` / `Mixed Content` browser policies by cleanly identifying the delta between secure contexts (`HTTPS` on frontend) and unsecure origin boundaries (`HTTP` on EC2), forcing proper Next.js Server-Side routing.

---

## 🔒 3. Implementation Plan (v4: The BYOK Era)

**Core Pivot:** AI compute costs shift from Smasher to the user. Scanning (Trivy + Semgrep) stays free on our infra. AI fixes use the user's own API key (BYOK). $5/mo platform fee = near-pure profit.

### The Two Products

| Product | Use Case | Scan Type | AI Cost | Speed |
|---------|----------|-----------|---------|-------|
| **Web Dashboard** | Deep audit before delivery | Trivy + Semgrep + BYOK AI | User pays their provider | 30–60s |
| **VS Code Extension** | Daily habit while coding | Semgrep + BYOK AI | User pays their provider | < 1s |

### Tech Stack
| Layer | Choice | Why |
|-------|--------|-----|
| **Frontend** | Next.js 14 + Tailwind CSS v4 | SSR, dark mode, component architecture |
| **Backend** | FastAPI (Python 3.11+) | Async, Docker orchestration |
| **Database** | Supabase (PostgreSQL + Auth) | Free tier, Row Level Security (RLS) |
| **Scanners** | Trivy + Semgrep OSS (Docker) | CVEs, secrets, taint analysis, 30+ languages |
| **AI Brain** | **15-Model BYOK Router** | **$0 cost to Smasher** |
| **Payments** | Stripe Checkout | $5/mo platform fee |

---

## 🧠 4. The AI Router — The Brain Swap

### Architecture
We support a 15-model strict menu via a dynamic factory adapter logic (`ai_service.py`).

* **Google:** Gemini 2.5 Flash, Gemini 2.5 Pro, Gemini 2.0 Flash, Gemini 1.5 Pro
* **Anthropic:** Claude 3.5 Sonnet, Claude 3.5 Haiku, Claude 4 Opus
* **OpenAI:** GPT-4o, o4-mini

**Zero-Knowledge Key Handling:** User LLM keys are **never stored** in the database. They arrive via an `X-LLM-Key` header, are used in-memory for one API call, then discarded. No logs, no persistence. This eliminates the legal liability of storing third-party credentials.

### Secure Exception Handling Contract
Errors are rigorously sanitized:
- 1. NEVER echo back the user's API key in errors or logs.
- 2. NEVER persist the key to disk, database, or log files.
- 3. Return clean error messages (`invalid_key`, `rate_limited`, `quota_exceeded`).

---

## 🏗 5. Data Flow & Hybrid BYOK Design 

### The Two-Key System

1. **Smasher Key (Authentication)**
   - Generated in Dashboard, stored as SHA-256 hash in Supabase.
   - Authenticates VS Code extension to the Smasher Backend. Proves Pro-tier subscription status.
2. **LLM Key (Compute - BYOK)**
   - Generated by User, directly at Google/Anthropic/OpenAI.
   - Stored purely in Browser Session Storage or VS Code Secure SecretStorage.
   - Powers the AI Brain Adapter.

### Free vs. Pro Tier Matrix

| Feature | 🆓 Free (The Hook) | ⚡ Pro ($5/mo) |
|---------|--------------------|-----------------|
| **Scanning** | Public repo + ZIP scans | ✅ Same + deeper rules |
| **Findings Visibility** | **3 worst** (severity-weighted) | **All unmasked** |
| Remaining findings | 🔒 Blurred + lock icon | ✅ Fully visible |
| **AI Features (BYOK)** | ❌ Locked | ✅ User's own key |
| **VS Code Extension** | ✅ Free install but no scans | ✅ Full inline scanning |

---

## 🛡️ 6. DevSecOps Teardown & Footprint Sanitization

To uphold the zero-cost requirement and guarantee no security vectors were left abandoned, a rigorous teardown sequence was executed at the conclusion of the sprint:
1. **Container Halt:** Executed `docker compose down` to gracefully orphan and terminate the backend application layer on EC2.
2. **Compute Incineration:** Triggered the `Terminate Instance` instruction in the EC2 Console, automatically wiping the attached EBS root volumes to ensure zero residual storage billing.
3. **Frontend Wiping:** Deleted the Next.js application within the Amplify Console to sever the CI/CD pipeline.
4. **Credential Purging:** Verified the complete deletion of the scoped GitHub PAT.

---

*(End of Technical Architecture File)*
