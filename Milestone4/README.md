# FreightQuote AI — Milestone 4

**Infosys Springboard Internship 7.0 · Batch 4 · Agentic AI Track**  
**Milestone 4: Docker, Copilot Question Feeding, Tuning, Presentation and Documentation**

FastAPI · SQLite · LangGraph · Hybrid RAG · Docker · Optional NVIDIA runtime · PowerPoint

---

## 1. Project overview

FreightQuote AI is an agentic maritime freight quoting and fleet-monitoring application. It brings together freight quote preparation, sea-route planning, weather and customs checks, carrier information, operational approvals, audit history, simulators and an AI Copilot.

Specialist agents and business rules handle operational decisions. LangGraph coordinates the quote workflow and conditional re-planning. The Copilot uses supported taught answers, database-backed question handling and knowledge retrieval to explain available evidence. It should not invent freight prices or operational figures.

Milestone 4 carries forward the earlier FreightQuote AI work and adds a Docker-oriented local launch package, additional Copilot teaching datasets, integration modules, screenshots and an eight-slide presentation.

> **Implementation status:** This README distinguishes repository files from evaluation targets that still require measured testing. A file being present does not by itself prove that its feature works on every computer or hardware mode.

## 2. Milestone 4 objectives

The mentor's Milestone 4 asks the team to:

1. Package the application in Docker so it can be started with Docker Compose.
2. Teach at least 200 distinct questions that the Copilot could not previously answer reliably.
3. Tune the Copilot and demonstrate measured before/after answer-rate improvement.
4. Validate FULL, LITE and OFF hardware execution modes.
5. Prepare exactly eight presentation slides.
6. Publish setup instructions, measured results, screenshots, dependencies, team contributions and mentor details.

The current repository package provides a Dockerfile, Compose files, an entrypoint, application modules, two teaching CSV files and presentation assets. The remaining evaluation items must be verified using the running application.

## 3. Features carried forward

| Area | Description |
|---|---|
| Freight quoting | Quote workflow with route, weather, pricing, customs, margin, document and alert specialists. |
| Route planning | Sea-lane route selection and route alternatives. |
| Weather and risk | Weather-related route risk and re-planning logic in the application. |
| Fleet monitoring | Watcher/agent workflows for operational conditions and anomalies. |
| Simulators | Freight and operational what-if simulation modules. |
| Approvals | Approval workflows, role restrictions and audit-related functionality. |
| Authentication and RBAC | FastAPI application with role-aware access inherited from earlier milestones. |
| AI Copilot | Copilot integration with question handling, taught-question data and knowledge retrieval components. |
| Docker packaging | CPU-oriented Docker build and Compose service, with an optional NVIDIA Compose overlay. |
| Presentation | Eight-slide PPTX and PDF files are included in `presentation/`. |

## 4. Repository structure

The Milestone 4 directory contains these key files and folders:

```text
Milestone4/
├── README.md
├── Dockerfile
├── docker-compose.yml
├── docker-compose.gpu.yml
├── entrypoint.sh
├── requirements.txt
├── requirements-lite.txt
├── integrated_m3_entry.py
├── server.py / member2_*.py
├── domain_freight.py
├── live_engine.py
├── sim_fq.py / sim_fq_v2.py
├── copilot_pro.py
├── qa.py
├── analyst.py
├── rag.py
├── gpu.py
├── llm_engine.py
├── taught_questions.csv
├── additional_questions.csv
├── screenshots/
└── presentation/
    ├── README.md
    ├── FreightQuote_AI_Milestone4.pptx
    └── FreightQuote_AI_Milestone4.pdf
```

The integration launcher `integrated_m3_entry.py` imports the integrated FastAPI application and wires in the supplied simulator extensions. The container entrypoint launches it with Uvicorn on port 8000.

## 5. Technology stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Application runtime used by the Docker image. |
| FastAPI | HTTP API and application server. |
| Uvicorn | ASGI server used to launch the application. |
| SQLite | Persistent application data. |
| LangGraph | Agent workflow coordination. |
| scikit-learn | Specialist ML components used by the freight application. |
| NumPy / pandas | Data processing and numerical operations. |
| RAG components | Knowledge retrieval and Copilot evidence support. |
| Hugging Face Transformers | Optional language/translation model support in the application code. |
| Docker / Docker Compose | Container build, service launch and persistent volume management. |
| NVIDIA Container Toolkit | Optional GPU passthrough on a compatible Docker host. |
| PowerPoint / PDF | Milestone presentation deliverables. |

The checked-in `requirements.txt` and `requirements-lite.txt` currently contain unpinned package declarations. Pin versions from the verified working environment before treating the dependency set as a reproducible final release.

## 6. Run the Docker application

### 6.1 Prerequisites

- Docker Desktop or Docker Engine with the Docker Compose plugin.
- On Windows, Docker Desktop with WSL2 enabled.
- Available host memory and disk space for the image, application data and any model caches.
- Port 8000 available on the host.

### 6.2 Prepare the environment file

The Compose file references a local `.env` file. The repository currently does not contain `.env.example`; create a local `.env` file before starting Compose.

Example for a local demonstration:

```dotenv
APP_KIND=Freight
ENABLE_CPU_LLM=0
COPILOT_GENERAL_PROVIDER=local
PERSIST_DIR=/app/data
DEMO_MODE=1
JWT_SECRET_KEY=replace-with-a-long-random-secret
ADMIN_EMAIL_ID=admin@infosys.com
ADMIN_PASSWORD=replace-with-a-private-demo-password
HF_TOKEN=
```

Generate a random secret on Linux/macOS/WSL with:

```bash
openssl rand -hex 32
```

On Windows PowerShell, generate a random value using a trusted local password generator or PowerShell cryptographic APIs, then place it in `.env`.

Keep the real `.env` file private. Never commit JWT secrets, Hugging Face tokens, email passwords, database files or generated credentials.

**Demo account caution:** the current configuration defaults to demo mode and includes a demonstration Admin password fallback if `ADMIN_PASSWORD` is not supplied. Set a private password before launching. Do not expose a demo deployment publicly with default credentials.

### 6.3 Build and start

From the repository root:

```bash
cd Milestone4
docker compose up --build -d
docker compose ps
```

Check the health endpoint:

```bash
curl -f http://127.0.0.1:8000/api/health
```

Open the application:

- Main application: http://localhost:8000/
- Welcome page: http://localhost:8000/welcome

View logs:

```bash
docker compose logs -f freightquote
```

Stop the service and retain its named data volume:

```bash
docker compose down
```

Remove the service and its persistent volume only when you intentionally want to delete its stored application data:

```bash
docker compose down -v
```

The current Compose configuration stores persistent data in the `freightquote_data` named volume mounted at `/app/data`.

### 6.4 Optional NVIDIA overlay

The repository includes `docker-compose.gpu.yml`, which requests all NVIDIA GPUs for the service. It is an optional overlay, not proof that GPU inference is configured or validated.

On a compatible Linux Docker host with NVIDIA drivers and NVIDIA Container Toolkit installed:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up --build -d
```

Verify GPU visibility in the Docker environment before relying on this profile. Docker Desktop/WSL2 GPU support depends on host configuration.

### 6.5 Current Docker implementation notes

The checked-in configuration currently has these characteristics:

- `Dockerfile` uses `python:3.11-slim` and installs `requirements-lite.txt`.
- `docker-compose.yml` starts one service named `freightquote` on host port 8000.
- The service has a persistent named volume, restart policy, CPU and memory limits.
- The Dockerfile defines a health check against `/api/health`.
- `entrypoint.sh` launches `integrated_m3_entry:app` with one Uvicorn worker.
- `docker-compose.gpu.yml` adds NVIDIA GPU access when supported by the host.

The current entrypoint does not implement the mentor's requested automatic hardware selection logic. The checked-in Compose files also do not provide separate, verified FULL/LITE/OFF model profiles. Treat those modes as **pending implementation and validation**, not as completed features, until the code and System Check demonstrate them.

## 7. Copilot question feeding

The mentor requires at least 200 distinct, initially unanswered questions. The topic minimums in the instruction add up to 220 questions:

| Topic | Minimum |
|---|---:|
| Incoterms | 25 |
| Customs and HS codes | 25 |
| Shipping documents | 20 |
| Container and cargo types | 20 |
| Freight rates and surcharges | 25 |
| Demurrage and detention | 15 |
| Ports and congestion | 20 |
| Weather and route risk | 20 |
| Marine insurance | 15 |
| Trade finance | 15 |
| App and KPI definitions | 20 |
| **Total topic minimum** | **220** |

### 7.1 Teaching workflow

1. Sign in with an authorized Admin account.
2. Open **Admin → Teach Copilot**.
3. Use the question test area or Copilot to identify unanswered, weak-match or incorrect responses.
4. For definition questions, provide a short reviewed answer and relevant keywords.
5. For broader subject areas, add suitable source documents to the knowledge base.
6. For live operational values, repair the intent or SQL mapping so the value is retrieved from the database rather than hard-coded as a teaching answer.
7. Re-test every question after teaching.
8. Export the final taught-question data as `taught_questions.csv`.

CSV import format:

```csv
question,answer,keywords
"What is demurrage?","Demurrage is a charge for keeping a container at the terminal beyond the permitted free time.","demurrage terminal free time"
```

Use distinct questions. Rephrasings of the same question should not be counted as separate unique questions.

### 7.2 Teaching data currently present

The current repository contains:

| File | Supplied data rows (excluding header) |
|---|---:|
| `taught_questions.csv` | 60 |
| `additional_questions.csv` | 20 |
| **Total supplied** | **80** |

This is a count of rows in the supplied CSV files, not a verified count of questions successfully imported into the application's database. The current checked-in package is therefore **120 rows short of the 200-question threshold**, before duplicate and quality review. Add and validate further distinct questions, import them through the application, and confirm the live Admin counter before claiming completion.

## 8. Copilot tuning and evaluation

The mentor requests a measured before/after comparison, at least 90% answer rate after tuning, 20 successful spot checks, and validation across all hardware modes.

### 8.1 Tuning workflow

1. Run the complete reviewed question set before making changes.
2. Record total questions, acceptable answers, weak matches, unanswered questions and response time.
3. Review incorrect or weak responses.
4. Correct the answer or keywords, add missing knowledge documents, refine intent routing, or correct whitelisted SQL mappings as appropriate.
5. Run the same test set again.
6. Review the sources and database evidence for each answer.
7. Run the required spot checks and repeat the tests in each supported hardware mode.

### 8.2 Results table — complete with actual test evidence

| Measure | Before tuning | After tuning |
|---|---:|---:|
| Reviewed questions tested | Pending measurement | Pending measurement |
| Correct / acceptable answers | Pending measurement | Pending measurement |
| Answer rate | Pending measurement | Pending measurement |
| Weak-match answers | Pending measurement | Pending measurement |
| Unanswered questions | Pending measurement | Pending measurement |
| Median response time | Pending measurement | Pending measurement |

Calculate answer rate using the same reviewed test set for both runs:

```text
Answer rate (%) = acceptable answers / total questions tested × 100
```

Do not use the number of CSV rows, routing counts or model responses as a substitute for reviewed answer accuracy. Do not enter estimated results in this table.

### 8.3 Required quality checks

- Short, relevant answer with supporting sources where available.
- No unrelated tables for ordinary knowledge questions.
- No repeated, broken or contradictory text.
- No unsupported operational figures.
- SQL-derived numbers must match database evidence.
- Insufficient evidence should produce a clear “I do not know” response.
- Test typo repair, follow-up questions, chart requests, small talk and a translated question.
- Confirm that OFF mode still supports the intended SQL, taught-answer and RAG paths if/when OFF mode is implemented.

### 8.4 Hardware-mode evidence

| Mode | Mentor's target | Current repository evidence |
|---|---|---|
| FULL | Compatible NVIDIA GPU with 12 GB+ VRAM; selected language and translation models on GPU. | Not verified end-to-end in this package. |
| LITE | Smaller/quantized model on a 4–8 GB GPU or suitable CPU. | Not verified end-to-end in this package. |
| OFF | Both large language/translation models disabled; SQL, RAG and taught answers remain available. | Not verified as a selectable mode in the current launcher. |

For each mode, record host CPU/RAM/GPU, selected model, model load time, memory use, response time and System Check output. Use the same reviewed questions when comparing modes.

## 9. Application architecture and code map

| File/module | Responsibility |
|---|---|
| `integrated_m3_entry.py` | Integration launcher; wires GPU loader behavior, simulator extensions and the FastAPI application. |
| `server.py`, `member2_server.py`, `member2_copilot_server.py` | FastAPI server and Copilot/application integration. |
| `domain_freight.py` | Freight domain workflows and specialist agent logic. |
| `live_engine.py` | Agent runtime, actions, approvals and audit-related processing. |
| `sim_fq.py`, `sim_fq_v2.py` | Freight simulator implementations and extensions. |
| `copilot_pro.py` | Copilot orchestration and answer handling. |
| `analyst.py`, `qa.py` | Operational question handling and database/intent support. |
| `rag.py` | Knowledge retrieval functionality. |
| `gpu.py`, `llm_engine.py` | Model status, optional model loading and inference support. |
| `config.py` | Environment configuration, data directory, database path and secret handling. |
| `Dockerfile` | Container image definition. |
| `docker-compose.yml` | Default local service and persistent volume. |
| `docker-compose.gpu.yml` | Optional NVIDIA GPU overlay. |
| `entrypoint.sh` | Container startup and Uvicorn launch. |

The integration launcher connects the supplied extensions while retaining the existing application modules. Review the source modules when explaining individual contributions; do not describe a module as modified unless you actually changed it.

## 10. Presentation

The presentation folder contains:

- `presentation/FreightQuote_AI_Milestone4.pptx` — editable PowerPoint deck.
- `presentation/FreightQuote_AI_Milestone4.pdf` — PDF copy.

The required eight-slide order is:

1. Title — project, team, batch and mentor.
2. Problem Statement — freight quoting and operational risk.
3. Our Solution — agentic workflow and architecture.
4. Tech Stack — technologies and their purpose.
5. AI Copilot — answer layers, teaching and measured results.
6. AI Agents — quote agents, fleet watchers and approval example.
7. Challenges and Future Implementation — problems, fixes and next steps.
8. Thank You — team, mentor, repository and Q&A.

Use actual application screenshots and verified project measurements. The presentation README notes that metrics and acceptance evidence absent from the supplied archive remain unverified; update them only after collecting real test results.

## 11. Screenshots and evaluation evidence

The `screenshots/` directory contains images supplied with the Milestone 4 package. Review each image and retain accurate captions when preparing the final README gallery.

The mentor specifically requires these five screenshots from the final working run:

1. Terminal showing successful `docker compose up` and a healthy service.
2. Admin → System Check showing the actual active mode and model status.
3. Admin → Teach Copilot showing the verified 200+ question counter.
4. Copilot answering a freight question with visible citations/sources.
5. Admin → Copilot Insights showing measured before/after answer rates.

Also capture the broader demo evidence where available:

- Login, registration, profile and an actual restricted action returning HTTP 403.
- Home dashboard and the relevant application pages.
- Each agent run and its Simulator tab.
- Actions, approval chain and audit log.
- Admin dashboard, System Check, roles and access.
- Copilot SQL answer/chart, RAG answer with sources, taught answer, “I do not know” and translated question.
- Knowledge-base documents and chunk information.
- Docker Compose service status, built image and resource usage.
- FULL, LITE and OFF System Check evidence only after those modes have actually been implemented and tested.
- Final presentation slides.

Do not use a screenshot from another person's machine as proof that your own Docker setup or metrics passed. Label reference screenshots accurately.

## 12. Team and mentor

**Programme:** Infosys Springboard Internship 7.0  
**Batch:** 4  
**Project:** FreightQuote AI  
**Team label in earlier repository documentation:** Team 03  
**Mentor listed in the evaluation email:** Mohamedsipli M

Names present in the supplied Milestone 4 package:

- Anshu Bauskar
- Bhargav Srikar Chegu
- Md Shahabuddin
- Ankit Kumar
- Sahana NS

Confirm the final official roster, spelling, member roles and individual contributions with the team before submission. Add a concise, factual contribution statement for each member. Do not attribute work to a member without confirming it.

## 13. Security and data handling

- Keep `.env`, JWT secrets, Hugging Face tokens, email credentials and other secrets out of Git.
- Do not commit runtime `.db`, `.sqlite` or `.sqlite3` files.
- Exclude local caches, logs, generated credentials and private user data.
- Use demo-only accounts for evaluation.
- Set a private Admin password before launching.
- Do not expose the application publicly without reviewing authentication, demo defaults and deployment security.
- The persistent Docker volume contains application data; use `docker compose down -v` only when you intend to delete it.
- Verify the exact data directory and backup strategy before moving the app to another machine.

## 14. Final submission checklist

### Repository and Docker
- [ ] `Dockerfile`, `docker-compose.yml`, `docker-compose.gpu.yml` and `entrypoint.sh` are present.
- [ ] Add and verify `.env.example` (the current repository copy is missing it).
- [ ] Pin and verify package versions in `requirements.txt`.
- [ ] Confirm a clean Docker build and successful `/api/health` check.
- [ ] Confirm persistent data survives `docker compose down` and restart.
- [ ] Implement and test the requested FULL/LITE/OFF selection before claiming all modes work.

### Copilot
- [ ] Add at least 200 distinct, reviewed questions (topic minimums total 220).
- [ ] Import questions and verify the live Admin counter.
- [ ] Export the final `taught_questions.csv`.
- [ ] Record before/after answer rate and weak-match counts using the same test set.
- [ ] Achieve and evidence the required 90%+ after-tuning answer rate.
- [ ] Complete 20 spot checks and mode-specific tests.

### Presentation and documentation
- [ ] Confirm exactly eight slides in PPTX and PDF.
- [ ] Use actual screenshots and verified measurements.
- [ ] Add screenshot captions and confirm all required evidence is present.
- [ ] Confirm the official team roster, individual contributions and mentor details.
- [ ] Update the root repository README to link to this Milestone 4 README.
- [ ] Check the repository for secrets, database files and duplicate `.git` folders.

---

## Related project documentation

- [Milestone 1 README](../Milestone1/README.md)
- [Milestone 2 README](../Milestone2/README.md)
- [Milestone 3 README](../Milestone3/README.md)
- [Milestone 4 presentation notes](presentation/README.md)

**Submission note:** This README documents the files and implementation visible in the repository at the time of review. Pending checklist items are intentionally not presented as completed results. Update this document after the final local Docker and Copilot evaluation runs.
