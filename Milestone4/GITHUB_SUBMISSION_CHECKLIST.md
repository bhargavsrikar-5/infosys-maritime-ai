# GitHub submission checklist — Milestone 4

Use this checklist before the final Infosys Springboard submission. Keep the working application code unchanged unless a real test identifies a defect.

## 1. Required repository files

- [x] `Dockerfile`
- [x] `docker-compose.yml`
- [x] `docker-compose.gpu.yml`
- [x] `entrypoint.sh`
- [x] `requirements.txt`
- [x] `requirements-lite.txt`
- [x] `README.md`
- [x] `GITHUB_SUBMISSION_CHECKLIST.md`
- [x] `taught_questions.csv`
- [x] `additional_questions.csv`
- [x] `presentation/` contains PPTX and PDF files
- [ ] `.env.example` — included in this patch; copy it into the repository
- [ ] `.dockerignore` — included in this patch; copy it into the repository
- [ ] `.gitignore` — included in this patch; copy it into the repository

The checkboxes above describe the state found during the repository comparison plus the files supplied in this patch. Verify them after copying.

## 2. Required live-application evidence screenshots

Capture each item from the real running application. Do not fabricate screenshots, edit counters, or invent metrics.

- [ ] `01-docker-startup.png` — terminal showing `docker compose up --build -d` completed and `docker compose ps` shows the service healthy.
- [ ] `02-admin-system-check.png` — Admin → System Check showing the actual active hardware mode (FULL/LITE/OFF) and AI/model status.
- [ ] `03-teach-copilot-counter.png` — Admin → Teach Copilot showing the actual verified import counter. The target mentioned in the submission checklist is 200/200; report the real result if it differs.
- [ ] `04-copilot-citations.png` — a freight-related Copilot question and answer with visible citations/source references.
- [ ] `05-copilot-insights-before-after.png` — before/after answer-rate comparison from the actual evaluation run.

Hide passwords, JWT secrets, API keys, private email addresses and personal data before sharing screenshots.

## 3. Presentation verification

The repository has both `presentation/FreightQuote_AI_Milestone4.pptx` and `presentation/FreightQuote_AI_Milestone4.pdf`. Their binary contents were not validated in the repository comparison. Open both and verify:

- [ ] Exactly eight slides/pages in each format.
- [ ] Both formats contain the same slide content and order.
- [ ] Required sequence: Title; Problem Statement; Our Solution; Tech Stack; AI Copilot; AI Agents; Challenges & Future Implementation; Thank You.
- [ ] All team names, contribution statements, screenshots and metrics are correct.
- [ ] No metric is presented as verified unless it was measured and can be reproduced.

## 4. Docker smoke test

From `Milestone4/`:

```bash
cp .env.example .env
```

Generate a secret with `openssl rand -hex 32` and set it as `JWT_SECRET_KEY` in `.env`. Then run:

```bash
docker compose up --build -d
docker compose ps
curl -f http://127.0.0.1:8000/api/health
docker compose logs --tail=100 freightquote
```

Confirm the container is healthy and the application works in a browser at `http://localhost:8000/`. Do not commit `.env`.

## 5. Copilot teaching data verification

The CSV versions compared during review contain 60 rows in `taught_questions.csv` and 20 rows in `additional_questions.csv` (excluding headers). This is 80 rows in the files, not proof of 200 successfully taught questions. Use the live Admin counter and actual import result as the source of truth.

## 6. Final GitHub hygiene

- [ ] `Milestone4/.env` is not tracked or staged.
- [ ] No passwords, API keys, JWT secrets or private credentials are committed.
- [ ] No local databases, logs, model caches or runtime data are committed unintentionally.
- [ ] All README image links resolve on GitHub.
- [ ] Both presentation links resolve on GitHub.
- [ ] A fresh clone can follow the documented Docker setup.
