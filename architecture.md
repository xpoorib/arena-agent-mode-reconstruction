# Architecture — Publicly Documented Conceptual Workflow

## Scope and Method

This document describes a **conceptual, publicly evidence-based model** of how Arena Agent Mode appears to process a user request. It is derived from two things only:

1. **Tier 1 — Official documentation**: Arena's help center and blog describe Agent Mode as autonomously building a plan and using built-in tools (web search, image generation, sandbox/bash, file writing, clarifying questions) to complete multi-step workflows (sources: [S1], [S2], [S4] in `sources/official-sources.md`).
2. **Reasoned interpretation** of that documentation.

This document does **not** describe, speculate about, or claim to know Arena's private architecture: no internal model identities, no routing algorithms, no hidden prompt text, no implementation details. Where a stage is an interpretation rather than a documented fact, it is labeled as such.

## Conceptual Workflow

The following flowchart is an **interpretive model** (Tier 3), drawn to organize experiments — not a diagram of Arena's internals.

```mermaid
flowchart TD
    A["User request<br/>(prompt + optional file uploads + enabled connectors)"] --> B["Task interpretation<br/>(objective, constraints, missing information)"]
    B --> BQ{"Material ambiguity<br/>or missing information?"}
    BQ -- "Yes" --> Q["Clarifying questions<br/>(documented capability)"]
    Q --> U["User clarification"] --> C
    BQ -- "No" --> C["Planning<br/>(multi-step plan; documented: agent 'autonomously builds a plan')"]
    C --> D["Tool selection<br/>(conceptual: web search, sandbox/bash,<br/>file tools, image generation, connectors)"]
    D --> E["Execution<br/>(commands run, files written,<br/>research performed, git operations)"]
    E --> F["Result interpretation<br/>(tool output evaluated against the plan)"]
    F --> GV{"Goal reached and<br/>results verified?"}
    GV -- "No" --> R["Plan revision / retry<br/>(error recovery)"] --> D
    GV -- "Yes" --> H["Final response<br/>(summary + artifacts in workspace / GitHub PR)"]
    H --> I["User feedback<br/>(documented: feedback controls and 'keep working')"]
    I -- "Keep working / new instruction" --> C
```

## Stage-by-Stage Model

| # | Stage | Status | Public basis (see `sources/official-sources.md`) |
|---|-------|--------|--------------------------------------------------|
| 1 | **User request** — prompt, optional file uploads (PNG/WebP/JPEG/PDF/GIF/TXT/MD/CSV/HTML/XML/CSS/JS/JSON), optional enabled connectors. | Documented | S1: upload formats, chat bar, file upload; S5/S6: connectors opt-in per turn |
| 2 | **Task interpretation** — the agent determines the objective, constraints, and missing information. | Interpretation (standard agent behavior; consistent with documented clarifying-question capability) | S1: "it can ask you clarifying questions" |
| 3 | **Clarifying questions** — agent asks the user focused questions when needed. | Documented capability; exact triggering conditions unknown | S1 |
| 4 | **Planning** — the agent forms a multi-step plan. Arena states Agent Mode "autonomously builds a plan"; whether the plan is shown to the user, or its internal representation, is **unknown**. | Documented at feature level; representation unknown | S2, S1 |
| 5 | **Tool selection** — *conceptual level only*: the agent chooses among user-visible tools (web search, sandbox/bash, file writing, image generation, connectors). This project studies selection **as observable in the UI/transcript** and does not probe private routing. | Documented toolset; selection mechanism private and out of scope | S1, S5, S6 |
| 6 | **Execution** — bash commands run in a sandbox; files are written to the session workspace; with GitHub connected, work happens in a sandbox copy of the repository. | Documented | S1, S3, S4 |
| 7 | **Result interpretation** — tool output is evaluated to decide next steps. | Interpretation (implied by documented multi-step autonomy) | S2 |
| 8 | **Verification surfaces** — user-visible verification aids: diff panel (last turn / full branch), Checks window (passing/failing/pending), in-browser preview on request. | Documented | S3, S4 |
| 9 | **Final response** — summary plus artifacts: workspace files (zip download) or a GitHub branch + pull request. | Documented | S1, S3 |
| 10 | **User feedback loop** — user gives feedback, approves/disapproves, or chooses "keep working"; the session continues. After a PR is merged or closed, the session can no longer push to GitHub. | Documented | S1, S3 |

## Environment Model (as documented)

```mermaid
flowchart LR
    subgraph Session["Agent Mode session"]
        Chat["Chat transcript"] --- WS["Workspace files<br/>(zip download; /download-workspace fallback)"]
        Chat --- SB["Sandbox / bash environment<br/>(disposable cloud environment)"]
        SB --- GH["GitHub connector<br/>(sandbox clone → working branch → commit → push → PR)"]
    end
    GH -->|"Diff tab, Checks window, preview"| UI["User-facing review surfaces"]
    WS --> UI
    Chat --> UI
```

Key documented properties of this environment:

- **Isolation**: with a repository connected, "Arena creates a separate copy of your repository so the agent can safely explore and edit your code" [S3]; agent code runs "in disposable cloud environments instead of directly on your local machine" [S4].
- **One PR per session**: "Each chat session currently supports creating a single pull request" [S3].
- **Push lockout after merge/close**: once the pull request is merged or closed, the session can no longer push to GitHub [S1].
- **Connector opt-in per turn**: "A tool is available to the model only when you have connected its service and enabled it for the current turn" [S6]; the agent loads only the tool definitions it needs ("lean context") [S6].
- **Graceful connector degradation**: "If a service is temporarily unavailable or needs to be reconnected, the agent lets you know and continues working on the rest of your task" [S6].

## What This Document Does Not Claim

- It does **not** claim Arena implements this pipeline internally, in this order, or with these components.
- It does **not** name or speculate about the orchestrator model used in any session (Arena documents that a model is randomly assigned per session and not revealed [S1]).
- It does **not** describe private tool routing, prompt construction, context-window management, or any hidden mechanism.
- It does **not** treat any stage above as verified until an executed experiment (Tier 2) supports it.

## How Experiments Use This Model

Each experiment in `experiments/` targets one or more stages of the conceptual workflow (e.g. test-01 targets stages 2–4; test-05 targets stages 6–9; test-06 targets the retry loop). Observations from executed experiments update this document's "Status" column: a stage moves from *Interpretation* toward *Documented-and-observed* only when real transcripts support it.
