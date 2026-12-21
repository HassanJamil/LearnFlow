# LearnFlow Architecture

LearnFlow is a **stateful, multi-stage LLM workflow** built from 36 n8n nodes behind a single webhook: `POST /webhook/learn`.

## 1. One webhook = one turn

Every click in the UI is one HTTP request. The workflow loads the learner's saved state, does one step, saves the new state, and replies.

```
Webhook → Config → Normalize Input → Get State → Route → Switch Route
                                                            ├─ NEW      → Detect File Type → Switch Ext → (Extract PDF | docx parser | Tika DOC)
                                                            │              → Normalize Text → IF Text OK → LLM Extract → IF Extract OK → LLM Pre-Quiz → Msg Out
                                                            ├─ GRADE    → Parse Answers → IF Answers OK → Grade & Decide → IF Exit
                                                            │              ├─ true  → Enter Guidance
                                                            │              └─ false → LLM Lesson → LLM Next Quiz
                                                            ├─ GUIDANCE → Coach → Guardrail
                                                            ├─ MSG      → Msg Out
                                                            └─ RESUME   → Resume
                         every path ends:  → Finalize → Save State → Respond
```

| Route | Triggered by | What happens |
|---|---|---|
| `NEW` | First turn with a `file` | Read file, extract objectives/concepts/problems, build pre-assessment |
| `GRADE` | Learner submits `answers` | Grade MCQ + rubric short answers, decide: remediate or exit |
| `GUIDANCE` | Learner chats in coaching | `Coach` replies, `Guardrail` audits |
| `MSG` | Errors / simple messages | Returns a message via `Msg Out` |
| `RESUME` | `action=resume` / `action=reopen` | Rebuilds the UI from the saved row |

**Single source of truth:** score, `cycleCount` and the exit decision (`score >= 8` or `cycleCount >= maxCycles`) are computed **only** in the `Grade & Decide` node. Nodes that produce lessons or quizzes never decide whether the loop ends.

### File reading
- `.pdf` → `Extract PDF` (text-based PDFs only; text under 50 characters is rejected).
- `.docx` → 4-node parser: `Convert docx to zip` → `Decompress zip` → `Extract XML field containing document` → `Extract Text`.
- `.doc` → `Tika DOC` (HTTP call to optional Apache Tika).
- Unknown types → `Unsupported`.
- `Normalize Text` truncates to 30,000 characters.

## 2. LLM isolation boundary

`problemSet` holds the assignment's actual problems. Only two nodes may read it:

| Node | Sees `problemSet`? | Role |
|---|---|---|
| `Coach` | Yes | Socratic hints, never final answers |
| `Guardrail` | Yes | Second LLM that audits the Coach's draft for answer leakage |
| `LLM Extract`, `LLM Pre-Quiz`, `LLM Lesson`, `LLM Next Quiz` | **No** | Work from objectives, concepts, gaps only |

This means lessons and quizzes cannot accidentally leak a solution, because they never receive the problems. Only the Coach does, and its reply must pass the Guardrail before reaching the learner.

## 3. RAG-like structured retrieval (no vector DB)

LearnFlow does not embed or search documents. Instead, each turn `Get State` retrieves the learner's row from the `learning_sessions` Data Table (keyed by `sessionId`) and injects only what that node needs:

- `problemSet` → `Coach` and `Guardrail`
- `gaps` → `LLM Lesson`, `LLM Next Quiz`, `Coach`
- `conversationHistory` → `Coach`
- `scoreHistory`, `quizHistory`, `activeQuiz` → grading and review UI

Retrieval is exact and structured, so it is cheap, deterministic and easy to debug. `Save State` upserts the row at the end of each turn, and `auditLog` records what happened.

## 4. Models

Ollama, model `qwen3.5:9b` (set in the `Config` node as `model` and `guardModel`), called with `think: false` and `num_ctx: 16384`.
