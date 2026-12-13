# 🚢 FreightQuote AI — Milestone 4
### Docker Deployment, AI Copilot Enhancement, Validation and Release

**Infosys Springboard Internship 7.0 · Batch 4 · Agentic AI Track**  
**Mentor:** Mohamedsipli M

FreightQuote AI is an agentic maritime freight quotation and fleet-monitoring platform. It brings together freight quotation workflows, predictive machine learning, ocean-constrained routing, weather-risk analysis, human-supervised decisions, multilingual conversational intelligence and what-if simulation.

Milestone 4 focuses on integrating and packaging the application for Docker deployment, improving the AI Copilot and its knowledge base, supporting different hardware configurations, validating the application and documenting the final project.

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Milestone 4 Objectives](#-milestone-4-objectives)
3. [Architecture and Data Flow](#️-architecture-and-data-flow)
4. [Main Features](#-main-features)
5. [AI Copilot — Mira V4](#-ai-copilot--mira-v4)
6. [AI Agents and Digital Twin](#-ai-agents-and-digital-twin)
7. [Technology Stack](#️-technology-stack)
8. [Project Structure](#-project-structure)
9. [Installation and Execution](#-installation-and-execution)
10. [Docker Hardware Modes](#-docker-hardware-modes)
11. [Validation and Evaluation](#-validation-and-evaluation)
12. [Screenshots](#-screenshots)
13. [Presentation](#-presentation)
14. [Limitations and Future Scope](#-limitations-and-future-scope)
15. [Security Notes](#-security-notes)

---

## 🎯 Project Overview

FreightQuote AI supports maritime freight teams in reviewing shipment information, preparing quotations, assessing route and operational risks, and accessing freight-related knowledge through an AI Copilot.

The application combines a web interface and API with operational data, specialist agents, simulation tools and knowledge-grounded question answering. Role-based access controls and approval workflows support human supervision of important operational decisions.

### Milestone 4 goals

- Package the integrated application for Docker deployment.
- Support CPU and NVIDIA GPU deployment configurations.
- Provide FULL, LITE and OFF AI execution modes where supported by the host hardware.
- Expand the Copilot's taught knowledge and improve question handling.
- Validate application workflows and document measured evaluation results.
- Provide a presentation and clear project documentation.

---

## 🏗️ Architecture and Data Flow

```text
                  Users / Administrators
                           |
                           v
                  FastAPI Web Application
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
   Freight Workflow    AI Copilot      Authentication
   and Quote Agents    / Mira V4        and RBAC
          |                |                |
          v                v                v
   Route, Weather,     SQL, Taught       Roles,
   Pricing, Customs,   Answers, RAG      Permissions
   Margin, Documents   and LLM           and Approvals
          |                |
          +----------------+
                   |
                   v
             SQLite Database
                   |
          +--------+---------+
          |                  |
          v                  v
    Fleet Watchers      Digital Twin
    and Monitoring      Simulations

             Docker Deployment
```

### Architecture and data provenance

- **Frontend and API:** FastAPI/Uvicorn, a server-driven JavaScript interface, Leaflet maps, Apache ECharts and Server-Sent Events (SSE).
- **Authentication and governance:** JWT-based authentication, password hashing and role-based access control.
- **Operational engine:** LangGraph coordinates the route, weather, pricing, customs, margin, document and alert workflow. Fleet watchers monitor operational conditions.
- **Predictive models:** Random Forest regression estimates base freight price; Random Forest classification estimates congestion; Isolation Forest identifies unusual quote economics.
- **Weather data:** Open-Meteo Forecast and Marine APIs provide weather and marine observations when available. Data is processed and cached by the application.
- **Geospatial routing:** Natural Earth coastline data, a navigable sea-lane graph, SciPy Dijkstra and Haversine distance calculations support route analysis. This is not a certified navigation product.
- **Operational data:** Seeded vessels, shipments, freight rates and model-training data are synthetic. Configured external feeds can supply corresponding real records. Live AIS and carrier feeds are not claimed as demonstrated.
- **Storage:** SQLite with write-ahead logging (WAL) stores application data, conversations, knowledge and audit records. Docker volumes can preserve application data and downloaded models.

External weather information should be treated as unavailable when an API observation is missing; missing values must not be presented as live observations.

---

## ✨ Main Features

### Freight quotation workflow

- Freight quotation and shipment information.
- Route and weather risk review.
- Pricing, customs and margin checks.
- Document checks and alerts.
- Human review and approval workflows.

### Route and weather intelligence

- Ocean-constrained route analysis.
- Weather and marine condition context.
- Route-risk scoring and possible re-planning.
- Map-based presentation of route information.

### Administration and access control

- User authentication and role-based access.
- Administrative dashboard and system checks.
- Approval workflows and audit records.
- Copilot teaching and insight interfaces.

### Data Feed Center

The application includes data-feed functionality for supported CSV, API-push, URL and folder-based inputs. Imported rows are subject to validation and duplicate/rejection handling.

---

## 🤖 AI Copilot — Mira V4

The AI Copilot provides a natural-language interface for supported maritime freight and application questions.

The codebase includes the following response capabilities:

1. **Taught answers:** Uses reviewed question-and-answer knowledge.
2. **SQL-backed answers:** Handles supported operational questions using authorized, read-only database access.
3. **Agent evidence:** Uses relevant information from supported application agents.
4. **Retrieval-augmented generation (RAG):** Retrieves relevant knowledge for supported questions.
5. **Language-model responses:** Optional contextual generation when the configured model is available.
6. **Multilingual support:** Language detection and translation components are available when enabled.

The Copilot should distinguish database-backed operational information from general knowledge responses. It should acknowledge when the available evidence is insufficient rather than inventing operational values.

### Question teaching

The project includes the following question datasets:

- `taught_questions.csv`
- `additional_questions.csv`

Use the Admin → Teach Copilot interface to review imports and confirm the actual number of records stored by the running application. A CSV row count is not, by itself, proof that every question was successfully imported or that every answer is accurate.

---

## ⚓ AI Agents and Digital Twin

The freight workflow contains specialist modules for:

- Route analysis
- Weather assessment
- Freight pricing
- Customs checks
- Margin analysis
- Document handling
- Alerts and monitoring

The Digital Twin and simulator modules support what-if scenarios, uncertainty analysis and mitigation comparisons. Simulations should be treated as scenario analysis; they do not automatically authorize changes to live operational records.

### Governance and approval logic

The application includes risk and approval logic. The documented risk calculation uses weather, customs and congestion components. Missing required customs documents or high risk can trigger a hold; pricing and margin thresholds can trigger review. Sensitive operations are subject to approval and audit workflows.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application and AI logic |
| FastAPI / Uvicorn | API and web application |
| SQLite | Application data storage |
| LangGraph | Agent workflow orchestration |
| RAG / BM25 / optional FAISS | Knowledge retrieval |
| Qwen model components | Optional language-model inference |
| NLLB-200 | Optional translation |
| scikit-learn | Predictive machine-learning components |
| Leaflet | Map interface |
| Apache ECharts | Data visualization |
| Docker | Application containerization |
| Docker Compose | Multi-container configuration |

---

## 📁 Project Structure

The Milestone 4 folder contains the application modules, Docker configuration, datasets, screenshots and presentation.

```text
Milestone4/
│
├── presentation/
├── screenshots/
├── static/
│
├── Dockerfile
├── docker-compose.yml
├── docker-compose.gpu.yml
├── entrypoint.sh
├── .env.example
│
├── integrated_m3_entry.py
├── server.py
├── config.py
├── db.py
├── authx.py
│
├── domain_freight.py
├── live_engine.py
├── live_rbac.py
├── sim_fq.py
├── sim_fq_v2.py
├── sim_fr.py
│
├── copilot_pro.py
├── copilot_plus.py
├── member2_copilot_server.py
├── intent_router.py
├── qa.py
├── rag.py
├── gpu.py
├── llm_engine.py
│
├── taught_questions.csv
├── additional_questions.csv
│
├── requirements.txt
├── requirements-lite.txt
├── selftest.py
└── README.md
```

The folder may contain additional supporting Python modules, test files and data assets not shown in this abbreviated structure.

---

## 🚀 Installation and Execution

### Prerequisites

- Python 3.10 or later.
- Docker Engine or Docker Desktop with Docker Compose v2.
- Git, if cloning the repository.

### 1. Clone the repository

```bash
git clone https://github.com/bhargavsrikar-5/infosys-maritime-ai.git
cd infosys-maritime-ai/Milestone4
```

### 2. Configure environment variables

Create a local environment file from the example:

```bash
cp .env.example .env
```

Generate a private JWT secret and configure it in `.env`:

```bash
openssl rand -hex 32
```

Do not commit the populated `.env` file to GitHub.

### 3. Build and start with Docker Compose

```bash
docker compose up --build -d
```

Check the running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

Open the application:

```text
http://localhost:8000/
```

If the application exposes a health endpoint in the selected configuration, verify it using the endpoint configured by the project.

### 4. NVIDIA GPU configuration

On a host with compatible NVIDIA drivers, NVIDIA Container Toolkit and Docker GPU support, use the GPU Compose overlay:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up --build -d
```

GPU operation depends on the host hardware, drivers, CUDA compatibility and model configuration. Confirm the active mode and model readiness in the application's System Check before a demonstration.

### 5. Stop the application

```bash
docker compose down
```

Docker volumes may contain application data and downloaded models. Remove volumes only when you intentionally want to delete that persistent data.

### 6. Run locally with Python (if required)

Create and activate a virtual environment:

```bash
python -m venv .venv
```

**Windows PowerShell:**
```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

Install the lightweight dependencies:

```bash
pip install -r requirements-lite.txt
```

Start the application using the entry point configured for your local setup. For the integrated FastAPI entry point:

```bash
python -m uvicorn integrated_m3_entry:app --host 0.0.0.0 --port 8000
```

---

## 🖥️ Docker Hardware Modes

The project is designed to support different AI execution configurations. The actual mode depends on the available hardware and the runtime configuration.

| Mode | Intended environment | Expected behavior |
|---|---|---|
| FULL | Supported NVIDIA GPU with sufficient VRAM | Runs the configured language and translation models using GPU resources. |
| LITE | Lower-memory GPU or supported CPU configuration | Uses lighter model settings and optional components to reduce resource usage. |
| OFF | Environments where model inference is unavailable or unsuitable | Disables optional model inference while retaining supported SQL, taught-answer and retrieval functionality. |

Use the application's System Check to confirm which mode is actually active. Do not report a mode as tested unless the application was started and checked in that mode.

---

## 📊 Validation and Evaluation

The project includes application self-test and test modules. The following evaluation details are documented in the supplied Milestone 4 material.

### Copilot teaching and evaluation observations

| Evaluation item | Recorded observation |
|---|---:|
| Teach Copilot interface observation | 668 / 200 records displayed |
| Enhanced import in the matched evaluation | 667 of 668 records accepted |
| Copilot Insights observation | 86% answered routes in a 7-question sample |
| Average answer time in that dashboard sample | 4,143 ms |
| Isolated exact retrieval/capacity check | 220 / 220 retrieved |
| Combined reported local functional checks | 84 / 84 |

These are different measurements and should not be treated as interchangeable. For example, successful retrieval of a stored answer does not prove that the answer is factually correct.

### Matched before-and-after Copilot evaluation

A matched evaluation compared the original application with the enhanced application using the same 220-question evaluation set.

| Question group | Questions | Before passed | After passed |
|---|---:|---:|---:|
| Exact taught questions | 170 | 0 | 166 |
| Paraphrases | 30 | 0 | 2 |
| New scenarios / holdout candidates | 20 | 0 | 0 |
| **Total** | **220** | **0** | **168** |

- Before: 0 / 220 passed the selected reference-agreement rubric.
- After: 168 / 220 passed the selected reference-agreement rubric.
- After result: **76.36% reference agreement**.
- Exact taught-question result: **166 / 170 (97.65%)**.

The evaluation indicates substantial improvement for exact taught questions. Paraphrased and unseen scenario questions remained challenging. The 76.36% figure is reference-answer agreement under the documented test setup; it is not an independently adjudicated factual-accuracy score. The 90% factual accuracy target is therefore not established by this result.

### Runtime measurement limitations

The supplied evaluation notes include a CPU LITE run with Qwen 0.5B and NLLB-200. The reported model loading times were approximately 168.8 seconds and 397 seconds respectively, and the reported generation throughput was approximately 0.2 tokens/second for one observed generation.

A matched ten-question performance benchmark across FULL, LITE and OFF—including model load time, memory use and per-answer latency—remains to be verified on the target hardware. Do not treat reference notebook measurements as integrated Docker benchmark results.

---

## 📸 Screenshots

The following screenshots are stored in the `screenshots/` folder. Keep the folder beside this README so GitHub can display the images using these relative paths.

### 1. Docker Status

![Docker Status](screenshots/Docker%20status.png)

*Docker status view.*

### 2. Agent Health

![Agent Health](screenshots/Agent%20Health.png)

*Agent health and status view.*

### 3. AI Copilot

![AI Copilot](screenshots/Copilot%20AI.png)

*AI Copilot interface.*

### 4. Teach Copilot

![Teach Copilot](screenshots/Teach%20copilot.png)

*Teach Copilot interface.*

---

## 📽️ Presentation

The Milestone 4 presentation is available in the `presentation/` folder.

- `FreightQuote_AI_Milestone4.pptx` — PowerPoint presentation.
- `FreightQuote_AI_Milestone4.pdf` — PDF presentation.

If the filenames in the GitHub folder differ, update the filenames above to match the uploaded files exactly.

---

## 🚧 Limitations and Future Scope

### Current limitations

- The matched evaluation result is below the 90% target.
- Paraphrased and unseen scenario questions need further improvement.
- FULL GPU and optional GGUF configurations require validation on the target hardware.
- The same ten-question benchmark across all three modes remains outstanding.
- Operational seed data is synthetic; live AIS and carrier integrations have not been demonstrated.
- The platform is a prototype and is not a certified maritime navigation or production freight decision system.

### Future scope

- Integrate validated live AIS, port, carrier and ERP/TMS feeds.
- Improve paraphrase retrieval and scenario-question reasoning.
- Conduct independent factual and multilingual evaluation.
- Benchmark model load time, memory and response speed across supported hardware.
- Expand route optimization with additional operational and sustainability objectives.
- Evaluate scalable cloud deployment and production security requirements.

---

## 🔐 Security Notes

- Keep `.env`, passwords, JWT secrets and API tokens out of GitHub.
- Do not commit private databases, model caches, logs or personal information.
- Use demo-only accounts for project demonstrations.
- Review authentication, network exposure and deployment configuration before making the application publicly accessible.

---

**FreightQuote AI — Infosys Springboard Internship 7.0 · Milestone 4**
