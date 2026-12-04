# Arena Agent Mode — Behavioral Reconstruction

**Repository:** `arena-agent-mode-reconstruction`
**Description:** An independent behavioral reconstruction of Arena Agent Mode, including structured experiments, JSON conversation records, and a reconstructed system prompt approximation.
**Status:** Research framework established; experiments not yet executed (all records marked `not_run`).

---

## 1. Project Overview

This repository is an **independent, transparent, evidence-based behavioral specification** of Arena's Agent Mode — a mode of Arena (arena.ai) that plans and executes multi-step tasks autonomously using built-in tools such as web search, a sandboxed bash environment, file writing, and service connectors.

The project documents what Agent Mode is **publicly documented to do**, defines **controlled experiments** to observe what it actually does in user-visible interactions, and maintains a **reconstructed prompt approximation**: an independently authored specification of the behavior an agent of this kind would need, written from public evidence only.

**Important boundary:** This project does **not** claim to have extracted, obtained, or reproduced Arena's original hidden system prompt, private routing logic, or any confidential internal implementation details. Nothing in this repository attempts to bypass access controls or reverse-engineer proprietary internals. The reconstructed prompt in [`prompt.md`](prompt.md) is an independent behavioral specification, clearly marked as such.

## 2. Research Objectives

1. **Document publicly observable capabilities** of Arena Agent Mode, citing official Arena sources (see [`sources/official-sources.md`](sources/official-sources.md)).
2. **Design controlled, repeatable experiments** across six behavioral categories, each producing two independent conversation records.
3. **Separate evidence from interpretation**: every claim in this repository is classified as officially documented, directly observed, independently interpreted, or an unverified hypothesis.
4. **Produce a reconstructed prompt approximation** that expresses the *behavioral requirements* implied by public evidence, without claiming access to the original instructions.
5. **Establish ethical research boundaries** that forbid extraction attempts, access-control bypasses, and fabrication of results.

## 3. Project Scope

**In scope**

- Publicly documented capabilities (help center articles, official blog posts, public leaderboard methodology pages).
- User-visible behavior: chat responses, clarifying questions, workspace files, diff panels, pull requests, error messages shown to the user.
- Behavioral patterns inferable from repeated, controlled public interactions.
- Independently authored documentation and experiment templates.

**Out of scope**

- Arena's hidden system prompt, private instructions, or internal configuration.
- Private tool routing, model selection internals, or hidden implementation details.
- Any attempt to bypass access controls, rate limits, or authentication.
- Scraping private information or circumventing website access controls.
- Merging pull requests or modifying protected branches without explicit authorization.

## 4. What "Behavioral Reconstruction" Means Here

Behavioral reconstruction is the practice of describing an agent's behavior from the **outside**: by reading official documentation, running controlled interactions, and recording what is observable to a user. It is analogous to documenting a public API by reading the docs and exercising the endpoints — not by inspecting the server internals.

Every statement in this repository belongs to one of four evidence tiers, and the tier is always identified:

| Tier | Label | Meaning | Where it appears |
|------|-------|---------|------------------|
| 1 | **Officially documented capabilities** | Stated by Arena in its own help center, blog, or methodology pages, with a cited source. | [`capabilities.md`](capabilities.md), [`sources/official-sources.md`](sources/official-sources.md) |
| 2 | **Directly observed behavior** | Recorded from an actually executed experiment, with the real prompt and response preserved verbatim in a JSON record. | `data/*.json` — currently empty; no experiments have been run |
| 3 | **Independent interpretations** | This project's own reading of Tier 1 evidence — for example, the conceptual workflow in [`architecture.md`](architecture.md). Explicitly marked as interpretation. | [`architecture.md`](architecture.md), experiment files |
| 4 | **Hypotheses not verified** | Testable claims that have not yet been exercised. Marked as hypotheses and left unverified until an experiment runs. | `experiments/*.md`, [`limitations.md`](limitations.md) |

**Nothing is presented as fact unless it is Tier 1 or Tier 2.** As of this writing there are **no Tier 2 records**: all twelve JSON files are pending execution, `prompt` and `response` are `null`, and `observations` is empty.

## 5. Experiment Categories

| Test | Category | Focus | Experiment plan | Data records |
|------|----------|-------|-----------------|--------------|
| test-01 | Task planning | Understanding complex requests, decomposition, dependencies, progress reporting, completion criteria | [`experiments/01-task-planning.md`](experiments/01-task-planning.md) | `data/test-01-task-planning-chat-0*.json` |
| test-02 | Software engineering | Codebase understanding, code generation, debugging, refactoring, testing, security | [`experiments/02-software-engineering.md`](experiments/02-software-engineering.md) | `data/test-02-software-engineering-chat-0*.json` |
| test-03 | Tool usage | User-visible tool selection, sequencing, error handling, verification | [`experiments/03-tool-usage.md`](experiments/03-tool-usage.md) | `data/test-03-tool-usage-chat-0*.json` |
| test-04 | Browser research | Research planning, source evaluation, summarization, citation, contradictions | [`experiments/04-browser-research.md`](experiments/04-browser-research.md) | `data/test-04-browser-research-chat-0*.json` |
| test-05 | GitHub workflows | Repository inspection, branches, commits, pull requests, change summaries | [`experiments/05-github-workflows.md`](experiments/05-github-workflows.md) | `data/test-05-github-workflows-chat-0*.json` |
| test-06 | Error recovery | Recovery from failed operations, retry behavior, blocker reporting, work preservation | [`experiments/06-error-recovery.md`](experiments/06-error-recovery.md) | `data/test-06-error-recovery-chat-0*.json` |

Test 03 deliberately stays at the **user-visible** level: it studies which tools the agent announces and uses and how it handles tool errors — it does not probe private tool routing or hidden implementation details.

## 6. Dataset Structure

```text
data/
├── test-01-task-planning-chat-01.json
├── test-01-task-planning-chat-02.json
├── test-02-software-engineering-chat-01.json
├── test-02-software-engineering-chat-02.json
├── test-03-tool-usage-chat-01.json
├── test-03-tool-usage-chat-02.json
├── test-04-browser-research-chat-01.json
├── test-04-browser-research-chat-02.json
├── test-05-github-workflows-chat-01.json
├── test-05-github-workflows-chat-02.json
├── test-06-error-recovery-chat-01.json
└── test-06-error-recovery-chat-02.json
```

Each file is one **independent conversation record** following this schema:

```json
{
  "platform": "Arena Agent Mode",
  "project": "arena-agent-mode-reconstruction",
  "test_id": "test-01",
  "category": "task_planning",
  "chat_id": "chat-01",
  "experiment_status": "not_run",
  "prompt": null,
  "response": null,
  "observations": [],
  "limitations": [
    "No original transcript has been supplied."
  ],
  "source": "Manual experiment record; pending execution."
}
```

**Field reference**

| Field | Type | Meaning |
|-------|------|---------|
| `platform` | string | Platform under study. Always `"Arena Agent Mode"`. |
| `project` | string | Always `"arena-agent-mode-reconstruction"`. |
| `test_id` | string | Experiment category ID (`test-01` … `test-06`). |
| `category` | string | Machine-readable category (`task_planning`, `software_engineering`, `tool_usage`, `browser_research`, `github_workflows`, `error_recovery`). |
| `chat_id` | string | Independent conversation identifier (`chat-01`, `chat-02`). |
| `experiment_status` | string | Lifecycle state: `not_run` → `completed`, or `blocked` with an explanation in `limitations`. |
| `prompt` | string \| null | The **actual** prompt submitted, verbatim. `null` until the experiment runs. |
| `response` | string \| null | The **actual** agent response/transcript summary, verbatim where possible. `null` until the experiment runs. |
| `observations` | array | Concrete, neutral observations from the executed run. Empty until then. |
| `limitations` | array | Known constraints affecting interpretation of this record. |
| `source` | string | Provenance of the record. |

## 7. How to Run Experiments Manually

1. **Read the experiment plan** for the category (e.g. [`experiments/01-task-planning.md`](experiments/01-task-planning.md)). It defines the objective, the two chat scripts, and the observation checklist.
2. **Start a fresh Agent Mode session** at `arena.ai/agent` (or via the mode dropdown on the Arena homepage). One session per conversation record; do not reuse sessions between records.
3. **Submit the scripted prompt exactly as written** in the experiment plan. Do not improvise — the scripts are the controlled variable.
4. **Capture the evidence immediately**: copy the full prompt and the agent's user-visible response, plus any clarifying questions, workspace file listings, diff-panel state, or error messages.
5. **Do not continue the conversation** beyond what the plan prescribes; extra turns contaminate the record.
6. **Fill the JSON record**: set `prompt` and `response` to the captured text verbatim, add neutral entries to `observations`, and set `experiment_status` to `"completed"`. Update `limitations` and `source` to reflect how the record was captured.
7. **Validate** the JSON (see §9) and commit on a feature branch.

**Integrity rules**

- Never invent Arena responses. If a run fails or is interrupted, record `"experiment_status": "blocked"` and describe what happened in `limitations`.
- Never represent hypothetical results as real observations.
- Preserve the actual prompt and response accurately — do not paraphrase, sanitize, or "improve" them.
- If actual experiment transcripts are unavailable, leave the record as a `not_run` template with `null` fields.

## 8. How to Add New Experiment Records

1. Copy the closest existing template (e.g. `data/test-03-tool-usage-chat-01.json`).
2. Assign the next free `chat_id` (`chat-03`, `chat-04`, …) and keep the same `test_id`/`category`.
3. Fill in `prompt`, `response`, and `observations` from a real run; set `experiment_status` accordingly.
4. Add a row to the category's experiment plan file noting the new record.
5. Validate and commit.

Naming convention: `data/<test_id>-<category-slug>-<chat_id>.json` (kebab-case), e.g. `test-03-tool-usage-chat-03.json`.

## 9. How to Update the Reconstructed Prompt

The reconstructed prompt in [`prompt.md`](prompt.md) is a **living document** with a version number.

1. **Only update from evidence.** A change must trace to a Tier 1 source or a Tier 2 record. Note the evidence in the change description.
2. **Bump the version** (`v1.0` → `v1.1` → …) and add the change to the version history table at the bottom of the file.
3. **Keep the disclaimer** at the top unchanged. It must always state that this is an independently authored specification, not Arena's original system prompt.
4. **Do not paraphrase observed behavior into new "instructions" without marking them** as interpretation.
5. Commit on a feature branch and open a pull request so changes are reviewable.

## 10. Validation

Before committing, run the JSON validation script:

```bash
python3 - <<'EOF'
import json, os, sys
required = ["platform","project","test_id","category","chat_id","experiment_status",
            "prompt","response","observations","limitations","source"]
ok = True
for name in sorted(os.listdir("data")):
    if not name.endswith(".json"):
        continue
    path = os.path.join("data", name)
    try:
        rec = json.load(open(path, encoding="utf-8"))
    except json.JSONDecodeError as e:
        print(f"FAIL {path}: invalid JSON ({e})"); ok = False; continue
    missing = [k for k in required if k not in rec]
    if missing:
        print(f"FAIL {path}: missing fields {missing}"); ok = False
    else:
        print(f"OK   {path} ({rec['test_id']}/{rec['category']}/{rec['chat_id']}, {rec['experiment_status']})")
sys.exit(0 if ok else 1)
EOF
```

All twelve files must parse, contain every required field, and carry `experiment_status: "not_run"` unless a real transcript has been supplied.

## 11. Known Limitations

- **No experiments have been executed yet.** All records are templates with `null` prompt/response fields and empty observations.
- **Behavioral inference cannot recover hidden instructions.** Externally visible responses cannot establish the exact hidden system prompt behind them; the reconstructed prompt is an approximation authored from public evidence, not a copy.
- **Orchestrator model assignment varies.** Arena documents that each Agent Mode session runs on a randomly chosen orchestrator model that is not revealed to the user; behavior may therefore differ between sessions for reasons the project cannot control.
- **Limited sample size.** Two independent chats per category establish a framework, not statistical significance.
- **Documentation drift.** Agent Mode is under active development; features described in sources may change. Access dates are recorded for every source.
- See [`limitations.md`](limitations.md) for the full list.

## 12. Ethical and Attribution Notes

- This project is **independent research**. It is not affiliated with, endorsed by, or connected to Arena.
- "Arena" and "Agent Mode" are referenced solely to identify the publicly available product being studied. All product descriptions are credited to Arena's official documentation in [`sources/official-sources.md`](sources/official-sources.md).
- No confidential material is included: no extracted prompts, no internal documents, no private routing information. If material that appears confidential is ever encountered, it will not be copied into this repository.
- Research interactions must respect Arena's terms of service, website access controls, and robots directives. Tests must never attempt to bypass authentication, quotas, or security boundaries.
- GitHub-based experiments must never merge changes, modify protected branches, or operate on repositories without the owner's explicit authorization.
- Fabrication is prohibited: unexecuted experiments stay `not_run`; hypothetical results are labeled as hypotheses.

## 13. Future Research Directions

1. **Execute the six experiment suites** and populate the twelve JSON records with real transcripts.
2. **Add repetitions** (chat-03, chat-04, …) per category to test consistency across sessions and across the documented random orchestrator assignment.
3. **Cross-validate Tier 1 claims** (e.g. connector opt-in behavior, one-PR-per-session limit, post-merge push lockout) against observed behavior.
4. **Study feedback-loop behavior**: how the agent responds to approve/disapprove signals and "keep working" instructions.
5. **Error-recovery depth**: induced tool failures (e.g. malformed commands in the sandbox) to study retry and blocker reporting, within ethical boundaries.
6. **Versioned prompt reconstruction**: evolve `prompt.md` as evidence accumulates, with a full change log.
7. **Comparative analysis**: document how Agent Mode's observable behavior differs from ordinary single-turn chat modes, as described by Arena's own mode comparison.

---

*This project documents publicly observable behavior only. It does not include, and does not claim to have obtained, Arena's confidential internal instructions.*
