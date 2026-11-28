Welcome to the CSEC2300-CapstoneProjectSorin wiki!

# CSEC 2300 Capstone Project: Insider Threat Investigation

Welcome to the official documentation and wiki for the **Lone Star Energy Ops** Insider Threat Investigation case study. This project simulates an enterprise security incident involving credential misuse and Data Loss Prevention (DLP) alerts, utilizing a fully containerized local AI and forensic analysis environment.

---

## 🏗️ System Architecture & Local Workbench

To ensure data privacy and independent execution, the investigation environment runs entirely locally via Docker Compose:

* **Ollama (`capstone_ollama`):** Local offline LLM runner hosting `llama3.2:3b` for local inference and automated analysis queries.
* **Open WebUI (`capstone_open_webui`):** ChatGPT-style graphical interface running at `http://localhost:3000` for interacting with the local model.
* **JupyterLab (`capstone_jupyter`):** Forensic workspace running at `http://localhost:8888`, mapped directly to the local `./docs` directory for script execution and document management.

---

## 📁 Repository Structure & Documentation

All core project deliverables are organized within the workspace:

| File Name | Description |
| :--- | :--- |
| `01_case_incident_brief.md` | Executive summary and overview of the simulated insider threat breach. |
| `02_asset_inventory.md` | Catalog of affected systems, endpoints, and user accounts. |
| `03_legal_statutes.md` | Applicable legal frameworks (CFAA, state regulations, compliance). |
| `04_chain_of_custody.md` | Evidence handling procedures and integrity verification protocols. |
| `05_evidence_inventory.md` | Log files, artifacts, and SHA-256 integrity hashes. |
| `06_incident_timeline.md` | Chronological mapping of malicious user actions. |
| `07_insider_threat_profile.md` | Behavioral and technical profile of the threat actor. |
| `08_mitre_attack_mapping.md` | TTP mapping aligned with the MITRE ATT&CK framework. |
| `09_executive_summary.md` | High-level overview for non-technical stakeholders. |
| `10_technical_forensic_report.md` | Deep-dive technical report with log excerpts and hashes. |
| `11_policy_recommendations.md` | Mitigation strategies aligned with NIST CSF and CIS Controls. |
| `12_ai_policy_and_ir_note.md` | Local AI-Use Policy, Incident Response (IR) Summary Note, and Accepted Residual Risk Register. |

---

## 🛡️ Governance Artifacts: AI-Use Policy, Risk Register & IR Note

### 1. Local AI-Use Policy
* **Approved Tooling:** All AI-assisted log triage and forensic summarization run exclusively on the offline containerized stack (`capstone_ollama` running `llama3.2:3b` via `capstone_open_webui`).
* **Zero Cloud Egress:** Uploading raw server logs, employee PII, SHA-256 manifests, or proprietary Lone Star Energy Ops files to external cloud LLMs is strictly prohibited.
* **Human-in-the-Loop Verification:** All AI-generated timeline summaries and MITRE ATT&CK mappings are manually verified against read-only (`:ro`) raw artifacts before inclusion in final reports.

### 2. Incident Response (IR) Summary Note
* **Incident ID:** `LSEO-IR-2026-014` (Off-Hours Privileged VPN Login & 4.2 GB Data Staging)
* **Containment Status:** Contained at `02:19 UTC` via automated DLP egress block and active VPN session revocation; zero confirmed external data loss.
* **Forensic Preservation & Legal Mapping:** Original artifacts hashed via SHA-256 and preserved under Chain of Custody (`04_chain_of_custody.md`) in alignment with CFAA (18 U.S.C. § 1030) and Texas Penal Code § 33.02.

### 3. Accepted Residual Risk Register
| Risk ID | Risk Description | Likelihood / Impact | Treatment | Compensating Controls |
| :--- | :--- | :--- | :--- | :--- |
| **RSK-01** | Authorized insider viewing sensitive data on screen or photographing monitor with a personal device | Low / Medium | **Accepted** | Screen watermarking, quarterly privileged access reviews, and UEBA alerting |
| **RSK-02** | Low-and-slow exfiltration of small file chunks below DLP bulk-transfer thresholds | Low / Medium | **Mitigated / Monitored** | Cumulative daily egress anomaly alerts and read-only (`:ro`) forensic mounts |



## 🚀 Getting Started

1. **Clone the repository:**
   ```powershell
   git clone [https://github.com/GalaxysWork707/CSEC2300-CapstoneProjectSorin.git](https://github.com/GalaxysWork707/CSEC2300-CapstoneProjectSorin.git)
   cd CSEC2300-CapstoneProjectSorin