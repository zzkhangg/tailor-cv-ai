# TailorCV

TailorCV turns a selectable-text PDF resume and a job description into a tailored draft that users can review and export. It uses a React and TypeScript frontend to drive a Spring Boot workflow, a stateless FastAPI processing service, and PostgreSQL persistence.

- **Typed HTTP integration.** Java extracts PDF text with PDFBox and validates the structured response from Python before saving it. Both services test the same canonical JSON fixture.
- **Source-grounded tailoring.** The model selects existing skills and experience bullets by index. Python rebuilds the result from the source resume and flags discarded suggestions.
- **Persisted results.** Java records completed and failed tailoring runs. Preview and PDF export use one server-side template and read the saved result without contacting the AI provider again.
- **Containerized deployment.** Docker Compose runs the local stack. Kubernetes manifests and GKE scripts define a two-node classroom demo with health probes and a rolling update and rollback procedure.

## Architecture and request flow

```mermaid
flowchart LR
    B["Browser · React / TypeScript"] -->|"Same-origin HTTP"| F["Nginx · Vite build"]
    F -->|"/api/v1"| J["Spring Boot · Java 21"]
    J -->|"Internal JSON over HTTP"| P["FastAPI · Python 3.12"]
    J -->|"JPA / Flyway"| D[("PostgreSQL 17")]
    P -.->|"Optional provider calls"| O["OpenAI API"]
```

| Component | Responsibility |
| --- | --- |
| Frontend | React, Vite and Tailwind CSS provide the upload and job form, request status, change review, HTML preview and PDF download. Nginx serves the build and proxies API requests. The Vite development server provides an API proxy for local development. |
| `resume-service` | Owns the public REST API, input validation, text extraction, workflow state and database access. Thymeleaf and OpenHTMLtoPDF produce the HTML and PDF from the same template. |
| `ai-service` | Owns rule-based parsing, optional AI extraction, provider calls and grounding checks. FastAPI and strict Pydantic models validate internal requests and outputs. The service has no database access. |

1. **Upload and save.** `POST /api/v1/resumes` validates the PDF, extracts text, calls `POST /internal/parse`, and stores the original PDF, raw text and validated canonical JSON. Failed extraction or parsing returns an error before a resume is saved. `POST /api/v1/jobs` validates and saves a job description separately.
2. **Tailor.** `POST /api/v1/tailor` loads the resume and job by UUID, saves a `PENDING` run, then calls `POST /internal/tailor` synchronously. Java saves the validated result as `SUCCEEDED` or records a sanitized failure as `FAILED` when it catches a processing error.
3. **Review and export.** The results page loads the stored run by ID and shows changes and potentially missing requirements. The preview and PDF routes render successful results on demand. Exported PDFs are generated per request.

## Contracts, persistence and failure handling

- **Data ownership.** Flyway creates `resumes`, `job_descriptions` and `tailoring_runs`. PostgreSQL stores original PDFs as `BYTEA` and resume and tailoring documents as `JSONB`. Runs have indexed foreign keys and a status constraint. Keeping originals in PostgreSQL gives replicas access to the same data without a separate file store, at the cost of larger database storage and backups. Hibernate validates the migrated schema.
- **Validation at both service boundaries.** Java checks PDF size (up to 5 MiB), MIME type, signature and extractable text. Nginx allows a 6 MiB API request body to accommodate multipart overhead. The job description must contain 30–20,000 characters. The services exchange typed `snake_case` JSON, with strict Pydantic models in Python and Java DTO and Bean Validation checks before persistence. See the [endpoint reference](docs/contracts/README.md) and [shared canonical fixture](docs/contracts/canonical-resume.json).
- **Grounding.** The default parser uses rules for supported resume layouts. Optional AI extraction accepts field values that occur in the PDF text after case and whitespace normalization. Tailoring filters invalid or repeated indices and checks that proposed missing phrases appear in the job description and are absent from the source JSON. These checks constrain the output and still require user review.
- **Bounded downstream calls.** Java defaults to a 2-second connect timeout, 5-second health read timeout and 45-second processing read timeout. The OpenAI client uses a 30-second timeout with up to one SDK retry. The Java deadline can expire while a provider retry is in progress. The public API returns sanitized errors such as `422` for unprocessable content, `502` for invalid downstream results, `503` for unavailable processing and `504` for timeouts.

## Run locally

Prerequisites are Docker with the Compose plugin, a running Docker daemon, Bash and Python 3. Use fictional resume and job data.

```bash
# Create .env if you do not already have one.
cp -n .env.example .env
# Set POSTGRES_PASSWORD in .env for a new local database.
bash start.sh
```

Open **http://localhost:3000**. The script builds the stack, waits for health checks and runs a smoke test that creates one fictional resume and job. For the browser workflow, run `python3 tests/fixtures/make_sample_pdf.py`, upload the generated `sample-resume.pdf`, and save a job description. The direct Java API defaults to **http://localhost:8080**. Use `docker compose down` to stop the stack and keep the database volume.

The basic upload and job workflow runs without a provider key. To enable tailoring, set `OPENAI_API_KEY` in `.env` and rerun `bash start.sh`. Tailoring sends the parsed resume and job description to OpenAI and may incur charges. After uploading a resume and saving a job, select **Tailor my resume** to open the review page. The key is supplied only to `ai-service`. Keep `AI_PARSE_ENABLED=false` for rule-based parsing. Setting it to `true` also sends extracted PDF text for every upload, including the startup smoke test. `RUN_PHASE4_SMOKE=true bash start.sh` opts into a fictional tailoring, preview and PDF export check.

### Tests and configuration checks

| Area | Command | Coverage |
| --- | --- | --- |
| Frontend | In `frontend`, run `npm ci`, `npm test` and `npm run build` with Node 22, as used in the image. | Testing Library workflows and TypeScript/Vite build. |
| Python | In `services/ai-service`, create a Python 3.12 virtual environment, install `python -m pip install -r requirements-dev.lock`, and run `python -m pytest`. | Parsing, strict contracts, grounded tailoring and mocked OpenAI failures. |
| Java | In `services/resume-service`, run `bash mvnw test` with Java 21 and Docker. | JUnit and Spring tests for extraction, client errors, contracts, rendering and PostgreSQL 17 persistence via Testcontainers. |
| Deployment | From the root, run `docker compose config --quiet` and `kubectl kustomize infra/k8s`. | Compose configuration validation and local Kubernetes manifest rendering. |

**Verified 3 December 2026.** All 24 Java tests passed, including six PostgreSQL integration tests. The frontend build and six frontend tests passed, as did 22 Python tests. Compose validation, Kubernetes manifest rendering and shell syntax checks passed. In isolated Compose testing with cached images and the updated Nginx configuration, the fictional upload, retrieval and job-creation workflow passed. A 5 MiB PDF returned `201`. Spring rejected a PDF one byte over that limit with `413`, and Nginx rejected a multipart request over 6 MiB with `413`. A fresh image build and live OpenAI tailoring were outside the smoke test.

## Docker and Kubernetes

Compose builds the three application images, starts PostgreSQL on a named volume and uses service names for internal DNS. Only Nginx and Java publish host ports, both on loopback. Java's `/api/v1/health` is a process check. Actuator readiness includes PostgreSQL and FastAPI health, while liveness is independent of downstream services.

The [GKE deployment guide](infra/k8s/README.md) documents Cloud Shell setup, tagged image builds in Cloud Build, Artifact Registry, Kustomize deployment and teardown. The manifests specify two replicas per backend, one frontend behind a public HTTP LoadBalancer, and one PostgreSQL StatefulSet with a 10 Gi `standard-rwo` PVC. The other Services use ClusterIP. A ConfigMap holds runtime settings and the deploy script creates a Kubernetes Secret from a local `.env.k8s`. The Deployments include readiness and liveness probes and resource limits. Java also has a startup probe.

The rollout script changes the Java image, waits for rollout status and can restore the previous revision. The current checkout already returns `demo-v2` from `/api/v1/version`. To demonstrate the original v1 → v2 → v1 sequence, start with a genuine v1 image and verify endpoint behavior before and after each change. The project operator reports running the GKE demo and testing rollout and rollback. This audit rendered the manifests locally and did not verify a live cluster.

## Demo limits and next steps

- This is a single-user classroom demo. Use fictional data only. The public GKE endpoint uses HTTP, and UUIDs identify records without enforcing user access. Authentication, authorization, TLS and data retention controls would be needed for real applicant data.
- Scanned documents need OCR. The default parser depends on the text layer and recognized layouts. Missing requirements are heuristic, and there are no measured ATS, accuracy or load-test results.
- A process exit can leave a tailoring run in `PENDING`. The synchronous workflow has no recovery worker, and failed requests return an error without exposing the persisted run ID. PostgreSQL is a single instance in the demo deployment.

## AI/MT usage acknowledgement

I used **OpenAI Codex (a ChatGPT coding assistant)** for implementation support, deployment guidance, cost review, and demo preparation. I am responsible for reviewing the AI-assisted material and the final work.

1. **AI/MT Tool:** OpenAI Codex. **Purpose of Use:** establish the initial project structure. **Prompts Used:** “Read `README.md` carefully. Implement Phase 1 only: create the monorepo skeleton, minimal React/Vite frontend, Spring Boot (Java 21/Maven) resume-service and FastAPI (Python 3.12) ai-service health endpoints, PostgreSQL Docker Compose setup, `.env.example`, and README local startup commands.” The full original English prompt appears at the end of this README. **Where the AI/MT Tool Was Used:** initial `frontend/`, `services/resume-service/`, `services/ai-service/`, `compose.yaml`, `.env.example`, and this README.
2. **AI/MT Tool:** OpenAI Codex. **Purpose of Use:** simplify and explain the Kubernetes deployment. **Prompts Used:** “Simplify `infra/k8s/` based on the suggestions above”; “Update the deployment procedure”; “Give me detailed commands for running it”; “Explain the project structure and how Kubernetes works so I can understand the whole project.” **Where the AI/MT Tool Was Used:** `infra/k8s/`, `scripts/gke/`, deployment sections of this README, `docs/architecture.md`, and live-demo preparation.
3. **AI/MT Tool:** OpenAI Codex. **Purpose of Use:** demonstrate a real Java change, rolling update, and rollback. **Prompts Used:** “I have reached the v2 rollout demo; implement a version change in the Java service”; “I have run the tests; do I need to save evidence?”; “Give me commands to capture evidence while the cluster is running.” **Where the AI/MT Tool Was Used:** the version endpoint and tests in `services/resume-service/`, `scripts/gke/demo.sh`, `docs/demo-checklist.md`, and demo preparation.

4. **AI/MT Tool:** OpenAI Codex. **Purpose of Use:** verify GKE pricing and distinguish Calculator figures from estimates. **Prompts Used:** “Can you use this link to check the number and the configuration?”; “The GKE Calculator shows USD 219.92 before other costs; check this CSV”; “Where did the other prices come from if the Calculator only includes the cluster?”. **Where the AI/MT Tool Was Used:** the proposal cost table, `docs/cost-estimate.md`, and explanations of the CSV and conditional GKE credit.

**AI/MT Tool in the application:** the optional OpenAI API (`gpt-4o-mini` by default) is a runtime feature, separate from Codex assistance. **Purpose of Use:** parse resume text only when explicitly enabled, and select source-grounded skills/experience bullets during tailoring. **Prompts Used:** the actual instructions and dynamically supplied fictional resume/job text are defined in `services/ai-service/app/ai_parsing.py` and `services/ai-service/app/tailoring.py`; the latter is exercised by the opt-in Phase 4 smoke test. **Where the AI/MT Tool Was Used:** those modules, their tests, and any fictional-data tailoring demonstration. No real applicant data should be used.

**Before submission:** This list covers the prompts available in this conversation and the Phase 1 prompt preserved below. It may not cover earlier Phase 2–4 development or other AI/MT tools, chats, or prompts. I must add any missing use with its actual tool, purpose, prompt(s), and affected files. These English translations must not be presented as verbatim English prompts.

**Original Phase 1 prompt**

> Read `README.md` carefully. Implement **Phase 1 only**: create the monorepo skeleton, minimal React/Vite frontend, Spring Boot (Java 21/Maven) resume-service and FastAPI (Python 3.12) ai-service health endpoints, PostgreSQL Docker Compose setup, `.env.example`, and README local startup commands. Keep service boundaries as specified. Do not add AI features or deploy to GKE yet. Run available checks, explain any failures, and list all changed files.
