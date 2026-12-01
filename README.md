![Illustration of Suphanut Meeyindee drawing a flowchart on a whiteboard. AI Engineer. Production LLM systems with evals and human review.](docs/header.jpg)

# Hi, I'm Suphanut Meeyindee

**AI Engineer | Production LLM systems with evals and human review | GPU platform**

I build production LLM systems that are measured before they ship,
with eval sets that have known answers and a person in the loop where a wrong value would hurt.

[LinkedIn](https://www.linkedin.com/in/suphanut-meeyindee) · [Portfolio](https://suphanut.pages.dev) · [Email](mailto:meeyindee.s@gmail.com)

---

## About Me

- **Role:** AI Engineer at a Thai debt-purchase and asset-management company, based in Nakhon Pathom, Thailand.
- **Experience:** AI Engineer since Mar 2026. Before that, Full Stack Developer Intern, Apr–Jun 2024 (Nuxt and TypeScript ERP modules).
- **Specialization:** Document AI (OCR, search, chat with data), LLM reliability, and self-hosted inference and fine-tuning.
- **Interests:** LLM evaluation with eval sets that have known answers, paired evals, LLM-as-judge, and human review.
- **Current Focus:** Self-hosted LLM serving and LoRA fine-tuning on a shared GPU server.

## Engineering Focus

- **AI & Machine Learning** — LoRA fine-tuning, OCR fine-tuning for Thai handwriting, and model choices made with paired evals.
- **AI Infrastructure** — Model deployments with vLLM on Kubernetes on a shared NVIDIA DGX B200, behind a LiteLLM gateway.
- **MLOps & LLMOps** — LLM canaries that check real token output, SLO checks, and eval gates before a model goes into use.
- **Software Engineering** — TypeScript and Python services, LLM tool calling, and tested web apps.
- **DevSecOps** — GitLab CI, auth guards on API routes, and secret masking before code reaches an LLM.

## Technical Expertise

| Domain | Technologies |
|---|---|
| Programming | Python, TypeScript, SQL |
| Generative AI | LLM, agents and tool calling, LangGraph, chat with data, citation checks |
| Document AI & Speech | OCR (Surya, VLM page parsers), ASR, field extraction, human review |
| Model Training & Evaluation | LoRA fine-tuning, paired evals, LLM-as-judge, eval sets with known answers |
| Model Serving | vLLM, LiteLLM |
| MLOps | Airflow, MLflow |
| Infrastructure | Kubernetes, NVIDIA DGX B200 |
| Data & Search | PostgreSQL, OpenSearch, Redis |
| Web & APIs | Fastify, NestJS, Next.js, React |
| Automation & Monitoring | n8n, LLM canaries, SLO checks |
| Testing & DevSecOps | pytest, Vitest, GitLab CI, open-source SAST scanners |

## Selected Projects

### 01. Document archive OCR, search and chat with data

> A team-built document platform that makes a very large archive searchable and lets an in-app assistant answer with page citations.

- **Problem:** The company had to move a very large document archive off a legacy commercial system. The PDFs' own text layer was too poor to search: only 2% of ~162K sampled pages passed a rule-based quality check, so the archive kept full OCR.
- **Responsibility:** The team built the platform. My part was the OCR worker, the ranking tiers of the search box, and the document tools and citation check of the chat-with-data assistant.
- **Solution:**
  - A Python OCR worker. If the OCR engine cannot be reached, the page goes back to the queue without using a retry. If the GPU fails, a circuit breaker stops the worker within a few pages.
  - One search box over structured fields and OCR text, with 7 fixed ranking tiers. Exact matches always rank first.
  - Assistant tools that read OCR pages under each user's access rights, and a check that removes every citation the model cannot back.
- **Architecture:** Queue-driven OCR worker → one search box over structured fields and OCR text → in-app LLM assistant with tool calling and a citation check.
- **Tech Stack:** Python, OpenSearch, PostgreSQL, NestJS / Fastify, React, LLM tool calling, Kubernetes, GitLab CI
- **Scale:** 67M+ document pages with OCR text from 65.5M unique page images (Nov 2026). The archive backfill finished on 18 Oct 2026 with 10 pages left failed.
- **Impact:** One box finds a document by contract number, name or a phrase on the page, and the assistant's answers open the exact page they cite (Nov 2026). With one letter missing from a name, 50 of 50 test queries found the person's documents in the top 10. On a 45-question Thai eval, the assistant scored 93.3% on the first run, then 100% with 0 made-up citations after a fix.

Company work, no public repository · [Case study](https://suphanut.pages.dev/#projects)

### 02. Call-quality scoring with ASR + LLM

> The reliability layer of a team-built pipeline that transcribes calls with ASR and scores them with an LLM.

- **Problem:** In Aug 2026 the LLM stopped generating for ~24 h, and no alert fired, because every health check still said OK.
- **Responsibility:** The team built the pipeline. My part was the reliability layer.
- **Solution:**
  - An hourly LLM canary that checks the LLM really generates tokens, not only that the endpoint answers.
  - An hourly SLO check: will today's calls be review-ready by 08:00 at the rate measured in the last hour?
  - A recent-first scoring queue: calls from the last 48 h go ahead of the backlog.
  - ASR limits of 20 concurrent jobs and 120 calls/min, below the ~160/min the GPU sustained after a CUDA out-of-memory burst.
- **Architecture:** Each check runs as its own scheduled n8n workflow. The first canary was a branch inside the monitor workflow and never ran, because n8n stops the whole run when the first node throws.
- **Tech Stack:** TypeScript, Fastify, PostgreSQL, Redis, n8n, LLM, ASR
- **Scale:** 100K+ calls scored on a typical business day (median 108,184 over 20 business days, Nov 2026). The backlog reached ~200K jobs after the Aug 2026 outage.
- **Impact:** If the LLM stops generating, the hourly canary should raise an alarm within the hour; a real outage has not tested it yet. After an outage, the last 48 h of calls are scored before the backlog. On 3 reported days in Aug 2026 (96K–99K calls each), p90 turnaround was 1.9–2.4 h against a 16 h target.

Company work, no public repository · [Case study](https://suphanut.pages.dev/#project-call-quality-scoring)

### 03. Self-hosted LLM serving and fine-tuning on a shared GPU server

> Model deployments and LoRA fine-tuning on a shared NVIDIA DGX B200, with model choices decided by paired evals.

- **Problem:** Many teams' models share one GPU server. For one document task, reading 5 handwritten fields on legal case pages, no off-the-shelf model we tested met the accuracy bar; the best passed 2 of 5 fields.
- **Responsibility:** I run model deployments with vLLM on the team's Kubernetes cluster. I am responsible for the LiteLLM proxy layer for internal LLM traffic: its config and spend logs.
- **Solution:** I set a pass threshold per field, then compared four options with paired 95% confidence intervals on the same 2,280 rows: the base model, LoRA fine-tunes, smaller 9B models, and a page parser feeding the fine-tuned model.
- **Architecture:** Internal LLM clients → LiteLLM gateway → vLLM deployments on Kubernetes on a shared NVIDIA DGX B200.
- **Tech Stack:** vLLM, LiteLLM, Kubernetes, NVIDIA DGX B200, LoRA, Airflow, MLflow, Python
- **Scale:** 30+ GPU pods across 5 namespaces on the shared server (33 counted on 26 Nov 2026).
- **Impact:** The LoRA fine-tune of Gemma 4 31B improved court names by +0.096 (1−CER, CI 0.061–0.132), but case numbers dropped by 0.10–0.12, so it seeds the next round, not production. Two smaller 9B models passed 0 of 5 fields. No version has passed all 5 fields yet, so none went to production.

Company work, no public repository · [Case study](https://suphanut.pages.dev/#project-inference-finetuning-b200)

## Engineering Achievements

| Area | Achievement |
|---|---|
| Performance | Archive search, heaviest case at 8 concurrent users: p95 from 1,008 ms to 681 ms by capping highlight work (9 of 10 runs passed). |
| Scalability | OCR text for 67M+ document pages (Nov 2026), and the reliability layer of a pipeline that scores 100K+ calls on a typical business day. |
| Model Quality | Fine-tuned Surya OCR for Thai handwriting: 0.033 CER on a 364-image test set; the base model scored 0.518 on that set in an earlier report. |
| Reliability | An hourly LLM canary that checks real token output, added after a ~24 h outage raised no alert. |
| Security | Auth guards at 98 API call sites in one security merge request. In one held-out test, AI triage of code scan findings kept 12 of 12 real issues and removed 8 of 12 false alarms (answer key checked by AI models, not yet by people). |
| Automation | A nightly recovery workflow for failed speech-to-text jobs: on its first night (Aug 2026), 15,005 rows were resubmitted and 94.80% recovered. |

## Engineering Principles

- Design for reliability and maintainability.
- Make decisions based on measurable evidence.
- Optimize after identifying actual bottlenecks.
- Build simple solutions before adding complexity.
- Treat security and observability as first-class concerns.
- Prioritize reproducibility and continuous improvement.
- Keep a person in the loop where a wrong value would hurt.

## Current Focus

- The next fine-tuning round for the 5-field handwriting task. No version has passed all 5 fields yet.
- Page parsers that feed page text to a fine-tuned model: in single runs, this passed 3 of 5 fields, against 2 of 5 for the base model. A control run is still to come.
- Archive full-text search for the chat-with-data assistant: built and tested, behind a feature flag that is not yet on in production (Nov 2026).

## Open Source & Contributions

- [chat-citation-check](https://github.com/fluke-suphanut/chat-citation-check): drop LLM citations that the tools never returned
- [n8n-llm-canary](https://github.com/fluke-suphanut/n8n-llm-canary): LLM canary and deadline SLO check for n8n
- [lark-agent-dispatch](https://github.com/fluke-suphanut/lark-agent-dispatch): chat bot that starts coding agents only after you approve
- [storybook](https://github.com/fluke-suphanut/storybook): case studies told as problem, approach and result

chat-citation-check and n8n-llm-canary use synthetic data. The first three repos were written with AI coding agents.

## Education & Certifications

- B.Eng. in Electronics and Computer Systems Engineering · Silpakorn University · 2021 – 2025

## Contact

- LinkedIn: [linkedin.com/in/suphanut-meeyindee](https://www.linkedin.com/in/suphanut-meeyindee)
- Portfolio: [suphanut.pages.dev](https://suphanut.pages.dev)
- Email: [meeyindee.s@gmail.com](mailto:meeyindee.s@gmail.com)
