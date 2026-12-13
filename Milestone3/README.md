# FreightQuote AI — Milestone 3

**Infosys Springboard Internship 7.0 · Batch 4 · Milestone 3**  
**FreightQuote AI**  
FastAPI · SQLite · RAG (FAISS + BM25) · LangGraph · Google Colab · T4 GPU

---

## 1. Project overview

FreightQuote AI is a maritime freight application that brings together freight quotation, route planning, carrier performance, weather and customs risk, and shipment monitoring. AI agents analyse freight and operational data and raise actions for human review. The AI Copilot answers operational questions using database queries and a retrieval-augmented knowledge base (RAG).

This milestone focuses on expanding the Copilot's knowledge base, providing a way to identify and teach unanswered questions, improving the agent simulators, and bringing the earlier authentication and role-based access work into the final application.

## 2. Milestone 3 objectives

- Build a freight and maritime knowledge base from public websites and PDF documents.
- Extract and chunk the source material, then create FAISS and BM25 indexes for retrieval.
- Support source-backed Copilot answers and an explicit “I do not know” response when the available evidence is insufficient.
- Identify unanswered or weakly answered questions and teach the Copilot through the Admin interface.
- Provide improved what-if simulators for Route, Quote, Carrier, Weather and Customs.
- Show simulator assumptions and outcome ranges, use repeatable random seeds, and run simulations against copied data rather than modifying live records.
- Integrate authentication, profiles, role-based permissions and Admin features into the application.

## 3. Features

| Area | Description |
|---|---|
| **Knowledge base builder** | Crawls configured public seed websites, discovers and downloads PDF files, extracts text, creates chunks and builds FAISS and BM25 indexes. |
| **Hybrid retrieval** | Combines semantic vector retrieval and BM25 keyword retrieval. The RAG notebook also includes a hybrid retrieval and reranking test flow. |
| **AI Copilot** | Uses taught answers, SQL/data handlers, agent context and RAG knowledge retrieval. When it cannot find sufficient evidence, it can return “I do not know” and record the question for review. |
| **Teach Copilot** | Admin can test lists of questions, review unanswered questions, add answers and keywords, import CSV data, and export taught questions. |
| **Route simulator** | Supports route disruption scenarios such as canal/strait closures and fuel-price changes, with route alternatives and cost/time comparisons. |
| **Quote simulator** | Supports margin, fuel and exchange-rate scenario changes and quote price-range analysis. |
| **Carrier simulator** | Models carrier reliability and capacity-shortage changes and ranks alternatives under disruption. |
| **Weather simulator** | Models storm conditions, wind and duration to estimate delays and demurrage exposure. |
| **Customs simulator** | Includes customs inspection and document-delay scenario logic for estimating holding impact. |
| **Monte Carlo analysis** | Simulator code provides distribution and risk summaries, including percentile measures such as P10, P50 and P90. |
| **Digital Twin and approvals** | What-if analysis is performed on a private copy of data; proposed operational actions can be sent for human approval and audit. |
| **Authentication and access** | The final application includes login, user roles, role-based access checks, Admin pages and audit-related functionality. |

## 4. Technologies used

| Technology | Purpose |
|---|---|
| Python | Main application and notebook language |
| FastAPI / Uvicorn | Web application backend and API |
| SQLite | Application and knowledge-base metadata storage |
| FAISS | Dense vector similarity search |
| BM25 / rank-bm25 | Keyword-based document retrieval |
| Sentence Transformers | Text embeddings and semantic retrieval |
| Cross-encoder | Reranking retrieved passages |
| LangGraph | Agent workflow support |
| scikit-learn | Predictive and anomaly-detection components used by the application |
| NumPy / pandas | Simulation, data processing and analysis |
| Qwen2.5-Instruct | Language-model response generation in the GPU application |
| NLLB-200 | Translation support in the application |
| Google Colab | Notebook execution environment |
| Google Drive | Persistent storage for generated knowledge-base assets and application data |

## 5. Project structure

```text
Milestone3/
├── README.md
├── FreightQuoteAI_RAG.ipynb
├── FreightQuote_AI_Final_Code.ipynb
└── screenshots/
    ├── Approval.png
    ├── Digital_twin.png
    ├── Gpu_model.png
    ├── Route_planner.png
    ├── Route_simulator.png
    ├── Route_simulator_1.png
    ├── Route_simulator_2.png
    ├── Weather_simulator.png
    ├── carriers_simulator.png
    ├── carriers_simulator_1.png
    ├── data.png
    ├── login.png
    ├── margin.png
    ├── quote_simulator.png
    └── quote_simulator_1.png
```

The notebooks generate the application modules in the Colab runtime. The generated Python modules are written under `/content/app/` when the final notebook is run; they are not separate source files in this submission folder.

## 6. Knowledge base and RAG

### 6.1 RAG notebook

Open `FreightQuoteAI_RAG.ipynb` in Google Colab. The notebook contains the crawler, document processing, chunking, embedding, FAISS/BM25 indexing, retrieval tests and export steps.

The saved notebook outputs record the following run:

| Measurement | Recorded result |
|---|---:|
| Configured seed websites | 118 |
| PDF manifest entries | 245 |
| Real PDFs identified | 241 |
| Documents kept after processing | 242 |
| Knowledge chunks generated | 9,130 |
| FAISS vectors in the build output | 9,130 |
| BM25 documents in the build output | 9,130 |

The notebook also records an additional embedding/export stage with 9,129 chunks embedded. The counts differ by one between stages in the saved run, so the final count should be checked in the running application's Admin → System check page after loading the exported knowledge base.

The source topics include Incoterms, HS codes, customs regulations, port operations, freight pricing, carriers and shipping strategy. The notebook writes the generated assets to Google Drive under `MyDrive/FreightQuote_AI/`, including the PDF cache, chunk data, FAISS/BM25 indexes and knowledge-base export.

### 6.2 Running the RAG builder

1. Open `FreightQuoteAI_RAG.ipynb` in Google Colab.
2. Select a GPU runtime where available.
3. Run the notebook cells in order and allow Google Drive access when prompted.
4. Review the crawler, document-processing and index-building output.
5. Confirm that the chunk and index files are created in `MyDrive/FreightQuote_AI/`.
6. Use the generated knowledge-base export/assets when starting the final application notebook.

> The counts above are the results recorded in the supplied notebook. Re-running the crawler can produce different totals because websites and downloadable documents can change.

## 7. Running the final application

1. Open `FreightQuote_AI_Final_Code.ipynb` in Google Colab.
2. Select **Runtime → Change runtime type → T4 GPU** (or another supported GPU runtime).
3. Run the notebook cells in order. The notebook installs dependencies and writes the application modules and front-end assets into `/content/app/`.
4. Allow Google Drive access if prompted and configure persistence as required by the notebook.
5. Add any required credentials through **Colab Secrets**. Do not paste passwords, API keys, tokens or other credentials directly into notebook cells.
6. Run the final launch cell and open the application URL printed by the notebook.
7. Sign in using the available demo account information shown by the running application's sign-in page, or use an account created through the application.
8. Open **Admin → System check** and confirm that the knowledge base and required models are available.

The first startup can take additional time because the language, embedding and reranking models may need to download and load. Start the notebook well before a live demonstration.

### Secrets and configuration

The final notebook supports configuration through Colab Secrets/environment variables. Depending on the features being used, these can include `JWT_SECRET_KEY`, `ADMIN_PASSWORD`, `EMAIL_ID`, `EMAIL_PASSWORD`, `HF_TOKEN` and `NGROK_AUTHTOKEN`. Only configure the values actually required for the selected run. Never commit real secret values to GitHub.

## 8. AI Copilot workflow

The application includes multiple answer paths so that the Copilot can use the appropriate source for a question:

1. **Taught answers:** previously saved questions and answers can be matched, including rephrased questions.
2. **Question handling:** greetings, follow-up handling and intent-specific question processing.
3. **Database answers:** structured operational questions can be answered using application data and SQL/data handlers.
4. **Agent context:** agent findings can support operational briefings and explanations.
5. **RAG retrieval:** topic questions can retrieve relevant passages from the knowledge base using vector and keyword search.
6. **Language-model response:** the model can produce a concise explanation from the available evidence when it is ready.
7. **Unanswered fallback:** when the Copilot cannot answer reliably, it can respond that it does not know and log the question for review.

### Teaching unanswered questions

1. Sign in with an Admin account.
2. Open **Admin → Teach Copilot**.
3. Use the question-testing area to test domain questions and identify unanswered or weak matches.
4. Add the correct answer and relevant keywords, or import a CSV with the columns `question`, `answer` and `keywords`.
5. Ask the question again and check that the saved answer is returned.
6. Use the page's export function to download the taught-question CSV when the teaching work is complete.

The notebook contains the teaching, import/export, unanswered-question backlog and Copilot-insights functionality. The SQLite database containing questions actually taught is runtime data and is not included in this ZIP. Therefore, this package does not claim a verified final count of 50 or more taught questions; confirm the count in **Admin → Teach Copilot** in the running application and include the exported CSV with the final submission.

## 9. Agent simulators

The simulator implementation is generated from the final notebook's `sim_fq.py` and Monte Carlo support modules. The simulator pages provide what-if controls and results for the five agents.

| Simulator | Scenario inputs and expected analysis |
|---|---|
| **Route** | Closed canals/straits and fuel-price changes; compare baseline, scenario and alternative routes by distance, time and cost. |
| **Quote** | Change target margin, fuel price and exchange rate; inspect price ranges and quote competitiveness. |
| **Carrier** | Change on-time reliability and available capacity; compare and rank alternative carriers during an outage. |
| **Weather** | Change storm area/intensity, wind and duration; estimate vessel delay and demurrage cost. |
| **Customs** | Change inspection rate and missing-document delays; estimate customs holding time and cost. |

The simulator and Monte Carlo code includes repeatable random seeds and percentile/risk calculations. Review the assumptions shown in each simulator before interpreting its results. Simulations are intended for what-if analysis and should not be treated as changes to live operational records.

## 10. Milestone 2 integration

The final application notebook includes the earlier user-access functionality as part of the application:

- Login and account/session handling.
- User roles and server-side permission checks.
- Admin-only areas for user/access management and application monitoring.
- Audit and approval-related functionality.
- Profile and access-related pages provided by the final application.

The exact pages and available actions depend on the role assigned to the signed-in account. Restricted actions should be checked using the application's role permissions; a user without the required permission should receive an access-denied response.

## 11. Screenshots

The screenshots below are the screenshots supplied in this Milestone 3 folder.

### Application and administration

**Login page**  
![Login page](screenshots/login.png)

**Approval queue**  
![Approval queue](screenshots/Approval.png)

**Digital Twin**  
![Digital Twin](screenshots/Digital_twin.png)

**GPU and models**  
![GPU and models](screenshots/Gpu_model.png)

**Application data**  
![Application data](screenshots/data.png)

### Route simulator

**Route planner**  
![Route planner](screenshots/Route_planner.png)

**Route simulator**  
![Route simulator](screenshots/Route_simulator.png)

**Route simulator scenario**  
![Route simulator scenario](screenshots/Route_simulator_1.png)

**Route alternatives comparison**  
![Route alternatives comparison](screenshots/Route_simulator_2.png)

### Quote simulator

**Quote simulator**  
![Quote simulator](screenshots/quote_simulator.png)

**Quote simulator scenario**  
![Quote simulator scenario](screenshots/quote_simulator_1.png)

**Margin analysis**  
![Margin analysis](screenshots/margin.png)

### Carrier and weather simulators

**Carrier simulator**  
![Carrier simulator](screenshots/carriers_simulator.png)

**Carrier ranking under disruption**  
![Carrier ranking under disruption](screenshots/carriers_simulator_1.png)

**Weather simulator**  
![Weather simulator](screenshots/Weather_simulator.png)

## 12. Deliverables and final checks

### Included in this Milestone 3 folder

- `FreightQuoteAI_RAG.ipynb` — knowledge-base crawler, processing, indexing and retrieval notebook.
- `FreightQuote_AI_Final_Code.ipynb` — final application notebook, Copilot, agents, simulators and Admin functionality.
- `screenshots/` — application and simulator screenshots supplied with the project.
- `README.md` — setup, workflow, features and project documentation.

### Complete before final evaluation/submission

- Run both notebooks in the intended Colab environment and verify the final knowledge-base chunk count in **Admin → System check**.
- Teach at least 50 distinct unanswered questions and verify the counter in **Admin → Teach Copilot**.
- Export the taught questions as `taught_questions.csv` and include it in this folder.
- Prepare the required presentation as both PPTX and PDF (maximum 6 slides, as specified in the milestone instructions) and include both files.
- Capture any additional required evidence, especially Customs simulator and Copilot insights/answer-rate screenshots, if not already captured.
- Clear notebook outputs before committing if they contain runtime data, and confirm that no credentials, tokens, database files or personal data are included.

---

**Scope:** This folder contains Milestone 3 only. Milestone 4 files and deliverables are not part of this submission package.
