# 🚢 FreightQuote AI — Milestone 4
### Agentic AI for Maritime Freight Pricing & Route Optimization

**Infosys Springboard Internship 7.0 · Batch 4 · Agentic AI Track**

Milestone 4 extends the FreightQuote AI platform by bringing the freight workflow, specialist agents, fleet monitoring, simulators, role-based operations and AI Copilot into an integrated application. This milestone also includes Docker deployment files, Copilot teaching datasets and presentation material.

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [What Milestone 4 Includes](#-what-milestone-4-includes)
- [System Architecture](#️-system-architecture)
- [AI Copilot](#-ai-copilot)
- [AI Agents and Simulators](#-ai-agents-and-simulators)
- [Technology Stack](#️-technology-stack)
- [Project Structure](#-project-structure)
- [Installation and Execution](#-installation-and-execution)
- [Application Screenshots](#-application-screenshots)
- [Copilot Teaching Data](#-copilot-teaching-data)
- [Presentation](#-presentation)
- [Team Contributions](#-team-contributions)
- [Security Notes](#-security-notes)

---

## 🎯 Project Overview

FreightQuote AI is an AI-assisted maritime freight decision-support platform. It is designed to help freight and logistics teams work with shipment information, freight quotes, route and operational risks, and shipping-related questions from a unified application.

The platform combines structured operational data, AI-assisted analysis, specialist agents, document retrieval and a Copilot interface. Role-based access controls help ensure that users can access the functions permitted for their role.

### Main objectives

- Support maritime freight quote workflows and operational decisions.
- Bring freight-related agents and monitoring tools into one application.
- Provide a Copilot for supported freight questions using available application data and knowledge.
- Support role-based access and approval workflows.
- Package the application for local deployment using Docker.

---

## ✨ What Milestone 4 Includes

- Integrated FastAPI application and web interface.
- Freight quote workflow and specialist agent modules.
- Fleet monitoring and operational simulator modules.
- Role-based access, approval flow and audit-related functionality.
- AI Copilot components for supported data questions, taught answers and retrieval.
- SQLite-backed application data.
- Dockerfile and Docker Compose configuration.
- Optional NVIDIA Docker Compose overlay.
- Copilot question CSV datasets.
- PowerPoint and PDF presentation files.

---

## 🏗️ System Architecture

```text
              User / Admin / Operations Team
                          |
                          v
                 FastAPI Web Application
                          |
          +---------------+----------------+
          |               |                |
          v               v                v
    Freight Workflow   AI Copilot      User Access
    & Quote Agents     & Retrieval     / RBAC
          |               |                |
          v               v                v
    Route / Pricing    SQL / Taught      Roles /
    Risk / Customs     Answers / RAG     Approvals
          |               |
          +-------+-------+
                  |
                  v
          SQLite / Application Data
                  |
                  v
        Fleet Watchers & Simulators

       Docker / Docker Compose Deployment
```

The diagram is a high-level view of the application modules and their relationships.

---

## 🤖 AI Copilot

The AI Copilot provides a natural-language interface for supported freight and operational questions.

Its codebase includes components for:

- Intent and question handling.
- Supported SQL/data-backed questions.
- Taught question-answer examples.
- Retrieval and knowledge-grounded responses.
- Optional language-model and translation support.

The response path depends on the question and the capabilities enabled in the running environment. The Copilot should return only information supported by its available data and knowledge sources.

### Copilot teaching datasets

The Milestone 4 package includes:

- `taught_questions.csv`
- `additional_questions.csv`

The CSV files supplied in this package contain 60 and 20 data rows respectively (80 rows total, excluding headers). The live application’s Admin → Teach Copilot counter should be used as the source of truth for the number of questions successfully imported and taught.

---

## ⚓ AI Agents and Simulators

Milestone 4 carries forward the freight workflow and its supporting agent and simulator modules.

The source package includes modules for freight-domain operations, live processing, quote simulation, monitoring and Copilot services. These modules support the integrated maritime workflow and provide the application with analysis and operational assistance.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main application and AI logic |
| FastAPI | Web application and API services |
| SQLite | Persistent application data |
| LangGraph | Agent workflow orchestration components |
| RAG components | Retrieval of relevant knowledge |
| Qwen / local LLM components | Optional language-model inference |
| NLLB-200 | Optional multilingual translation |
| Docker | Application containerization |
| Docker Compose | Container configuration and startup |

---

## 📁 Project Structure

```text
Milestone4/
│
├── integrated_m3_entry.py
├── server.py
├── member2_*.py
├── domain_freight.py
├── live_engine.py
├── sim_fq*.py
│
├── copilot_pro.py
├── qa.py
├── analyst.py
├── rag.py
├── gpu.py
├── llm_engine.py
│
├── Dockerfile
├── docker-compose.yml
├── docker-compose.gpu.yml
├── entrypoint.sh
├── .env.example
│
├── requirements.txt
├── requirements-lite.txt
├── taught_questions.csv
├── additional_questions.csv
│
├── screenshots/
└── presentation/
    ├── FreightQuote_AI_Milestone4.pptx
    └── FreightQuote_AI_Milestone4.pdf
```

---

## 🚀 Installation and Execution

### Prerequisites

- Python 3.10 or later.
- Docker Engine or Docker Desktop with the Docker Compose plugin.
- Git, if cloning the repository.

### Run using Docker

From the repository directory:

```bash
cd Milestone4
```

Create a local environment file:

```bash
cp .env.example .env
```

Generate a private JWT signing secret and set it as `JWT_SECRET_KEY` in `.env`:

```bash
openssl rand -hex 32
```

Build and start the application:

```bash
docker compose up --build -d
```

Check the running containers:

```bash
docker compose ps
```

Check the application health endpoint:

```bash
curl -f http://127.0.0.1:8000/api/health
```

View application logs:

```bash
docker compose logs --tail=100 freightquote
```

Open the application in a browser:

```text
http://localhost:8000/
```

To stop the application:

```bash
docker compose down
```

To stop the application and remove its persistent Docker volume:

```bash
docker compose down -v
```

### Optional NVIDIA GPU configuration

For a host configured with NVIDIA Container Toolkit and Docker GPU support, use the GPU Compose overlay:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up --build -d
```

GPU availability depends on the host, drivers and Docker GPU configuration. Check the actual runtime status in the application before describing a hardware mode as validated.

### Run locally without Docker

```bash
cd Milestone4
python -m venv .venv
```

Activate the virtual environment.

**Windows:**
```powershell
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

Install the lightweight dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements-lite.txt
```

Set the application environment variables.

**Linux / macOS:**
```bash
export APP_KIND=Freight
export ENABLE_CPU_LLM=0
export COPILOT_GENERAL_PROVIDER=local
export PERSIST_DIR="$PWD/runtime_data"
```

**Windows PowerShell:**
```powershell
$env:APP_KIND="Freight"
$env:ENABLE_CPU_LLM="0"
$env:COPILOT_GENERAL_PROVIDER="local"
$env:PERSIST_DIR="$PWD/runtime_data"
```

Start the application:

```bash
python -m uvicorn integrated_m3_entry:app --host 0.0.0.0 --port 8000
```

---

## 📸 Application Screenshots

The following screenshots are included in the `screenshots/` folder of this milestone. They provide visual examples of the application interface and modules.

### 1. Docker Status

![Docker Status](screenshots/Docker%20status.png)

*Docker-related status view included in the project screenshots.*

### 2. Agent Health

![Agent Health](screenshots/Agent%20Health.png)

*Agent health and status view.*

### 3. AI Copilot

![Copilot AI](screenshots/Copilot%20AI.png)

*AI Copilot interface.*

### 4. Teach Copilot

![Teach Copilot](screenshots/Teach%20copilot.png)

*Copilot teaching interface.*

---

## 📊 Copilot Evaluation and Tuning

Copilot evaluation should be documented using results collected from the running application.

| Evaluation item | Result |
|---|---|
| Questions imported | Verify using the Admin → Teach Copilot counter |
| Before-tuning answer rate | Enter measured result |
| After-tuning answer rate | Enter measured result |
| Response time | Enter measured result |
| Runtime mode tested | Enter the mode actually tested |

Use the same reviewed question set for before-and-after testing. Do not enter estimated answer rates or performance numbers; report only results obtained from the application.

---

## 📽️ Presentation

The Milestone 4 presentation is available in both formats:

- [PowerPoint presentation](presentation/FreightQuote_AI_Milestone4.pptx)
- [PDF presentation](presentation/FreightQuote_AI_Milestone4.pdf)

---

## 👥 Team Contributions

**Team:** Team 03 · Batch 4  
**Mentor:** Mohamedsipli M

| Team member | Contribution |
|---|---|
| Anshu Bauskar | Add verified contribution here |
| Bhargav Srikar Chegu | Add verified contribution here |
| Md Shahabuddin | Add verified contribution here |
| Ankit Kumar | Add verified contribution here |
| Sahana NS | Add verified contribution here |

Please replace the contribution descriptions with the exact module ownership agreed by the team.

---

## 🔐 Security Notes

- Keep `.env` and all private credentials out of GitHub.
- Do not commit JWT secrets, API tokens, mail credentials or passwords.
- Do not commit local runtime databases, logs, caches or private user data.
- Use demo-only accounts for demonstrations.
- Review authentication and deployment security before exposing the application publicly.

---

**FreightQuote AI — Infosys Springboard Internship 7.0 · Milestone 4**
