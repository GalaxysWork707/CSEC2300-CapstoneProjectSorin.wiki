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
| `12_ai_policy_and_ir_note.md` | Local AI-Use Policy, Incident Response (IR) Summary Note, and Accepted Residual Risk Register.. |

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```powershell
   git clone [https://github.com/GalaxysWork707/CSEC2300-CapstoneProjectSorin.git](https://github.com/GalaxysWork707/CSEC2300-CapstoneProjectSorin.git)
   cd CSEC2300-CapstoneProjectSorin