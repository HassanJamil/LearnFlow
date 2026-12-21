# LearnFlow – A Personalized Learning Companion

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Built with n8n](https://img.shields.io/badge/Built%20with-n8n-EA4B71?logo=n8n&logoColor=white)](https://n8n.io)
[![Ollama](https://img.shields.io/badge/LLM-Ollama-000000)](https://ollama.com)
[![Docker](https://img.shields.io/badge/Run%20with-Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com)

**LearnFlow** turns any uploaded assignment into a personal study session. It reads your file, quizzes you on the underlying concepts, teaches what you are missing, re-tests you, and then coaches you through the problems with hints, never final answers. It is open source, runs locally with **n8n**, **Ollama (`qwen3.5:9b`)** and **n8n Data Tables**, and uses a single-file HTML/CSS/JS interface.

## Interactive Workflow Preview

<n8n-demo workflow="https://raw.githubusercontent.com/HassanJamil/LearnFlow/main/workflows/learnflow-workflow.json"></n8n-demo>

> **Note:** GitHub's Markdown renderer removes custom HTML tags and scripts, so the `<n8n-demo>` tag above will not render on this page.
> 👉 **[Open the interactive viewer (GitHub Pages)](https://HassanJamil.github.io/LearnFlow/)** (served from `docs/index.html`).
> Below is a static diagram as a reliable fallback.

![LearnFlow workflow diagram](assets/workflow-diagram.png)

## Key Features

- 📄 **Upload `.pdf`, `.docx` or `.doc`**: `.docx` uses a built-in 4-node ZIP/XML parser; `.doc` needs optional Apache Tika.
- 🧪 **Diagnostic pre-assessment**: 6–8 mixed multiple-choice and rubric-based short-answer questions.
- 🔁 **Adaptive remediation loop**: up to 3 cycles, with a targeted `LOW` / `MID` / `HIGH` band personalized lesson for any uploaded assignment.
- 🧑‍🏫 **Socratic AI Coach + `Guardrail`**: a second LLM audits every coaching reply so final answers are never handed out.
- 📊 **Full quiz review across all tries**: filter by `All`, `Correct`, `Partial`, `Incorrect`.
- 🎨 **Progressive, stage-locked sidebar UI**, 4 color palettes (Sky & Slate, Sage & Seafoam, Sand & Terracotta, Plum & Rose), Light/Dark mode.
- 💾 **Session recovery** with `action=resume` and `action=reopen`.

> **Architecture note:** LearnFlow is a **stateful, multi-stage LLM workflow with a RAG-like structured retrieval pattern**. It retrieves `problemSet`, `gaps` and chat history from the `learning_sessions` table instead of using a vector database. See [docs/architecture.md](docs/architecture.md).

## Tech Stack & Tested Hardware

| Part | Details |
|---|---|
| Orchestration | n8n, **36 nodes**, 1 webhook `POST /webhook/learn` |
| LLM | Ollama `qwen3.5:9b`, `think: false`, `num_ctx: 16384` |
| Storage | n8n Data Tables (`learning_sessions`) |
| File parsing | Built-in PDF/DOCX extraction; optional Apache Tika for `.doc` |
| Frontend | Single-file HTML/CSS/JS (`ui/LearnFlow.html`) |

**Tested** on local n8n in Docker with: Intel(R) Core(TM) i9-14900HX (2.20 GHz), 32.0 GB RAM (31.7 GB usable), NVIDIA GeForce RTX 5070 Laptop GPU (8 GB).

## Repository Layout

```
.
├── README.md  LICENSE  .gitignore  .env.example  docker-compose.yml
├── workflows/learnflow-workflow.json
├── ui/LearnFlow.html
├── schema/learning_sessions.csv
├── docs/architecture.md   docs/index.html
├── assets/                 (screenshots)
└── samples/                (SampleAssignment1.pdf, SampleAssignment2.docx)
```

## Data Table Schema

Create an n8n Data Table named **`learning_sessions`** with these 15 columns (12 string, 3 number). You can import columns from [`schema/learning_sessions.csv`](schema/learning_sessions.csv), then set the three number columns manually.

| Column | Type | Purpose |
|---|---|---|
| `sessionId` | string | Learner/session key (primary lookup) |
| `currentStage` | string | Current stage of the flow |
| `assignmentSummary` | string | Short summary of the uploaded assignment |
| `objectives` | string | Extracted learning objectives (JSON) |
| `concepts` | string | Underlying concepts to teach/test (JSON) |
| `problemSet` | string | The assignment's problems. **Only `Coach` and `Guardrail` see it** |
| `scoreHistory` | string | Scores per attempt (JSON) |
| `activeQuiz` | string | Quiz currently shown to the learner (JSON) |
| `quizHistory` | string | All past quizzes and graded answers (JSON) |
| `conversationHistory` | string | Coaching chat history (JSON) |
| `gaps` | string | Weak concepts found by grading (JSON) |
| `auditLog` | string | Log of turn events |
| `cycleCount` | number | Remediation cycles completed |
| `maxCycles` | number | Max cycles (default 3, from `Config`) |
| `latestScore` | number | Most recent score out of 10 |

## Local Setup & Deployment (Docker)

1. **Create the Data Table.** In n8n, open the **Data tables** tab, create `learning_sessions`, and add the columns above.
2. **Start the stack.**
   ```bash
   cp .env.example .env
   docker compose up -d
   ```
   Open n8n at <http://localhost:5678>.
3. **Import the workflow.** *Workflows → Import from file →* `workflows/learnflow-workflow.json`.
4. **Bind the Data Table.** Open the `Get State` and `Save State` nodes and select your `learning_sessions` table.
5. **Pull the model** on your host:
   ```bash
   ollama pull qwen3.5:9b
   ```
6. **Configure the `Config` node.** Keep `ollamaUrl = http://host.docker.internal:11434` when n8n runs in Docker (use `http://localhost:11434` if n8n runs outside Docker). `model` and `guardModel` default to `qwen3.5:9b`; `maxCycles` defaults to `3`.
7. **Optional, `.doc` support (Tika):**
   ```bash
   docker run -d -p 9998:9998 apache/tika
   # or: docker compose --profile tika up -d
   ```
   `tikaUrl` in `Config` defaults to `http://host.docker.internal:9998`.
8. **Set environment variables** (already in `.env.example` / `docker-compose.yml`): `N8N_RUNNERS_TASK_TIMEOUT=1800` and a larger `N8N_PAYLOAD_SIZE_MAX` for big uploads.
9. **Activate** the workflow (toggle in the top right).
10. **Open the UI:** double-click `ui/LearnFlow.html`. In **Connection & session**, set the webhook URL to `http://localhost:5678/webhook/learn` and choose a Session ID.
11. **Verify** the endpoint is live (a 4xx/5xx JSON error is fine; a connection error is not):
    ```bash
    curl -i -X POST http://localhost:5678/webhook/learn -F sessionId=test -F action=resume
    ```
    Try the files in `samples/` for a first run.

## Cloud Deployment (n8n Cloud / Self-Hosted VPS)

What changes compared with local Docker:

- **Import & data:** import the workflow and create the `learning_sessions` Data Table on the cloud instance, then re-bind `Get State` and `Save State`.
- **Ollama endpoint:** replace `http://host.docker.internal:11434` in `Config` with a publicly reachable **HTTPS** Ollama/OpenAI-compatible endpoint, or a private VPN/tunnel to a GPU server. Keep API keys in n8n **Credentials** or environment variables, never hardcoded in the JSON.
- **Tika:** replace `tikaUrl` with a hosted Tika service URL if you need `.doc` support.
- **UI webhook URL:** in `LearnFlow.html` → **Connection & session**, use `https://<your-domain>/webhook/learn`.
- **CORS:** the `Webhook` node ships with `allowedOrigins: *`. Change it to your UI's domain.
- **Timeouts:** managed cloud plans have execution/response limits, so slow LLM calls may fail there. On a self-hosted VPS, set reverse-proxy timeouts (Nginx `proxy_read_timeout`, Caddy equivalents) to **900s or more**.

## Screenshots Gallery

| | |
|---|---|
| ![Upload](assets/upload-ui.png) **Upload** | ![Reading](assets/reading-objectives.png) **Reading & objectives** |
| ![Pre-assessment](assets/pre-assessment.png) **Pre-assessment** | ![Quiz review](assets/quiz-review.png) **Quiz review** |
| ![Short answer](assets/short-answer-grading.png) **Short-answer grading** | ![Wrong answer](assets/wrong-answer-feedback.png) **Wrong-answer feedback** |
| ![Lesson](assets/personalized-lesson.png) **Personalized lesson** | ![Coaching](assets/ai-coaching.png) **AI coaching** |
| ![Complete](assets/session-complete.png) **Session complete** | ![Canvas](assets/n8n-canvas.png) **n8n canvas** |

## Limitations & Roadmap

- Scanned/image-only PDFs are not supported (no OCR; extracted text must be at least 50 characters).
- Assignment text is truncated to 30,000 characters.
- Speed depends on your hardware; local LLM calls can take minutes.
- `.doc` files need the optional Apache Tika container.
- No user authentication: `sessionId` is stored in the browser's `localStorage`.
- A 9B local model can make occasional minor phrasing slips.

## License

Released under the [MIT License](LICENSE). © M. Hassan Jamil
