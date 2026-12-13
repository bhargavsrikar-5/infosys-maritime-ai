# FreightQuote AI — Milestone 4

**Infosys Springboard Internship 7.0 · Batch 4 · Agentic AI Track**

Milestone 4 carries forward the FreightQuote AI application and adds a Docker-oriented local
deployment package, Copilot teaching datasets, screenshots supplied by the team, and presentation
materials.

## Features carried forward
- FastAPI application with server-driven web UI.
- Freight quote workflow and specialist agents.
- Fleet monitoring watchers and operational simulators.
- Role-based access, approvals, audit trail and persistent SQLite data.
- Copilot paths for supported SQL/data questions, taught answers and knowledge retrieval.
- Dockerfile, Docker Compose configuration and environment template.

## Repository contents
| File/folder | Purpose |
|---|---|
| `integrated_m3_entry.py` | Launcher that wires the carried-forward application and extensions |
| `server.py`, `member2_*.py` | FastAPI server and extension modules |
| `domain_freight.py`, `live_engine.py`, `sim_fq*.py` | Freight workflow, agents and simulators |
| `copilot_pro.py`, `qa.py`, `analyst.py`, `rag.py` | Copilot, SQL/intent and retrieval components |
| `gpu.py`, `llm_engine.py` | Optional model loading and inference support |
| `Dockerfile`, `docker-compose.yml` | CPU-oriented Docker build and runtime |
| `docker-compose.gpu.yml` | Optional NVIDIA runtime overlay |
| `entrypoint.sh` | Container startup command |
| `requirements-lite.txt` | Lightweight CPU/demo dependencies |
| `requirements.txt` | Broader application dependency list |
| `taught_questions.csv` | Supplied initial taught-question dataset |
| `additional_questions.csv` | Additional Copilot Plus teaching examples |
| `screenshots/` | Images supplied in the teammate archive |
| `presentation/` | 8-slide PPTX and PDF |

## Run with Docker (recommended starting point)

Prerequisites: Docker Engine/Desktop with the Compose plugin.

```bash
cd Milestone4
cp .env.example .env
```

Generate a private signing secret and place it in `.env` as `JWT_SECRET_KEY`:

```bash
openssl rand -hex 32
```

Start the CPU-oriented demo:

```bash
docker compose up --build -d
docker compose ps
curl -f http://127.0.0.1:8000/api/health
docker compose logs --tail=100 freightquote
```

Open `http://localhost:8000/` in your browser. The `/welcome` route is also available.

Stop while retaining the persistent data volume:

```bash
docker compose down
```

To intentionally delete the persistent database volume as well:

```bash
docker compose down -v
```

**Important:** `.env` is local-only and must never be committed. The supplied Compose file uses a
conservative CPU profile. The NVIDIA overlay is intended only for a host where Docker can see the
NVIDIA GPU and NVIDIA Container Toolkit is installed:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up --build -d
```

Do not assume GPU support merely because the host laptop has an NVIDIA GPU; verify GPU visibility
inside the Docker host first.

## Run locally without Docker

```bash
cd Milestone4
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# Linux/macOS:
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements-lite.txt
export APP_KIND=Freight
export ENABLE_CPU_LLM=0
export COPILOT_GENERAL_PROVIDER=local
export PERSIST_DIR="$PWD/runtime_data"
python -m uvicorn integrated_m3_entry:app --host 0.0.0.0 --port 8000
```

On Windows PowerShell, set environment variables with `$env:APP_KIND="Freight"` syntax.

## Copilot teaching data — current verified package count

| CSV file | Data rows (header excluded) |
|---|---:|
| `taught_questions.csv` | 60 |
| `additional_questions.csv` | 20 |
| **Total supplied** | **80** |

The mentor's requirement is 200+ distinct unanswered questions and a live Admin counter showing
`200 / 200`. The supplied CSV files contain 80 rows, so this package does **not** claim the
200-question target is complete. Import/teach at least 120 additional unique, reviewed questions,
then ask them again and verify the counter in the running application. Avoid duplicate
rephrasings and do not count CSV rows as taught until the application confirms the import.

## Copilot tuning and measured results

The mentor requested a before/after answer-rate comparison, at least 90% after tuning, spot checks,
and validation in all supported runtime modes. No measured before/after metrics or test logs were
present in the supplied archive.

Record actual results here after running the test set:

| Measure | Before tuning | After tuning |
|---|---:|---:|
| Reviewed questions tested | Pending | Pending |
| Correct/acceptable answers | Pending | Pending |
| Answer rate | Pending | Pending |
| Weak-match answers | Pending | Pending |
| Median response time | Pending | Pending |

Do not fill this table with estimated or invented values.

## Screenshots and evaluation evidence

The `screenshots/` directory contains images supplied with the teammate's archive. They are
useful project visuals, but replace/add the following screenshots from your own final run before
submission:

1. Docker terminal showing successful startup and healthy service.
2. Admin → System Check showing the actual runtime/hardware mode and model status.
3. Admin → Teach Copilot showing the verified `200 / 200` counter.
4. Copilot answering a freight question with visible citations/sources.
5. Admin → Copilot Insights showing measured before/after answer rates.

Also capture role-based access (including a denied 403 action), agent and simulator runs, approvals,
audit trail, and the required Copilot examples.

## Hardware mode validation

The mentor specifies FULL, LITE and OFF modes. The teammate archive supplies a CPU-oriented Compose
profile and an optional NVIDIA overlay. It does not include proof that all three modes have been
implemented and validated end-to-end on the evaluation hardware. Test the actual host, record the
active mode and model state from System Check, and document load time, memory use and response time.
Never claim a mode passed unless you ran it.

## Presentation

- `presentation/FreightQuote_AI_Milestone4.pptx`
- `presentation/FreightQuote_AI_Milestone4.pdf`

The deck follows the required eight-slide sequence. Runtime metrics and evidence are explicitly
marked pending where the archive did not provide measured results.

## Team and mentor

- Team: Team 03 / Batch 4 (confirm the final roster with the team before submission)
- Names supplied in the teammate archive: Anshu Bauskar, Bhargav Srikar Chegu, Md Shahabuddin,
  Ankit Kumar, Sahana NS
- Mentor: Mohamedsipli M

Add each member's verified role and individual contribution before the evaluation.

## Security checklist

- Keep `.env`, JWT secrets, Hugging Face tokens and mail credentials out of Git.
- Do not commit runtime databases (`*.db`, `*.sqlite*`), logs, local caches or private user data.
- Use demo-only accounts for presentations; change demo credentials before any non-demo deployment.
- Do not expose the demo server publicly without reviewing authentication, secrets and deployment security.
