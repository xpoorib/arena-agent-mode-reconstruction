# Official Sources

Every source used by this project, with the fields required by the project spec: page title, URL, publisher, access date, relevant information, and the project claims it supports. **No URLs or citations are invented.** Each entry records how it was verified. If a source becomes inaccessible in the future, mark it `unavailable` here and remove dependent claims — never replace its content with assumed material.

**Access date for all sources below: 2026-12-04.** Verification methods used on that date: `fetched` = the page was retrieved and its content read directly; `search-verified` = the page was surfaced and its content confirmed via web-search excerpts of the page itself.

---

## S1. How to use Agent Mode on Arena

- **Page title:** How to use Agent Mode on Arena
- **URL:** https://help.arena.ai/articles/5432423882-how-to-use-agent-mode
- **Publisher:** Arena Help Center (help.arena.ai)
- **Access date:** 2026-12-04 (**fetched** — full content read)
- **Relevant information:** Agent Mode "autonomously builds a plan and uses its built-in tools to accomplish the entire multi-step workflow in one go"; built-in tools named: web search, image generation, bash with sandbox environment, file writing, clarifying questions, file upload; supported upload types (PNG, WebP, JPEG, PDF, GIF, TXT, Markdown, CSV, HTML, XML, CSS, JavaScript, JSON); Workspace panel and zip download; `/download-workspace` fallback URL; repository-connected workflow (works in a copy of the repo, commits to a working branch, opens a PR, Diff tab) vs. no-repo zip download; session push lockout after PR merged/closed; feedback and "keep working" controls; FAQ: difference from other modes; Agent Arena Index signals (Task Completion, Praise vs Complaint, Steerability, Bash Reliability); orchestrator model randomly chosen and not revealed.
- **Supports:** README (overview, scope, capabilities summary) · `capabilities.md` C1–C7, C10, C11 · `architecture.md` stages 1–3, 6, 9–10 and environment model · `prompt.md` (evidence basis for Core Identity, Planning, Execution) · `limitations.md` L3, L11 · `experiments/01–03`.

## S2. Empowering Users to Get More Done With Agent Mode

- **Page title:** Empowering Users to Get More Done With Agent Mode
- **URL:** https://arena.ai/blog/agent-mode
- **Publisher:** Arena (official blog), Arena Team
- **Published:** 4 Jun 2026 · **Access date:** 2026-12-04 (**search-verified**)
- **Relevant information:** Agent Mode launch announcement; "autonomously builds a plan"; built-in tools (web search, image generation, coding and technical assistance, file attachments, sandbox/bash for testing and iteration); example use cases (small business website, deep research, product launch); task-mix statistics (coding ~29%, research/planning ~11% each, workflow automation ~3.9%); users delegate but tighten control in follow-ups; Agent Arena leaderboard built from organic traces of real sessions; access via arena.ai/agent or mode dropdown.
- **Supports:** `capabilities.md` C1, C2–C4 · `architecture.md` stage 4 · `methodology.md` §3 (task-mix context for experiment design) · README overview.

## S3. How to use coding in Agent Mode

- **Page title:** How to use coding in Agent Mode
- **URL:** https://help.arena.ai/articles/1655691990-how-to-use-coding-in-agent-mode
- **Publisher:** Arena Help Center (help.arena.ai)
- **Access date:** 2026-12-04 (**fetched** — full content read)
- **Relevant information:** GitHub connection setup (connect account, Manage repositories, toggle GitHub on in Agent Mode); "At the start of a session, Arena creates a separate copy of your repository so the agent can safely explore and edit your code"; dedicated diff panel (latest turn or full branch); agent handles "cloning, committing, pushing changes, and creating pull requests"; in-session preview on request; Checks window (passing/failing/pending); "Each chat session currently supports creating a single pull request"; settings/disconnect behavior.
- **Supports:** `capabilities.md` C8 · `architecture.md` stages 6–8, environment model · `experiments/05` protocol and constraints · `limitations.md` L11 · `prompt.md` GitHub Operations section basis.

## S4. Coding in Agent Mode: From Idea to Shipping with GitHub

- **Page title:** Coding in Agent Mode: From Idea to Shipping with GitHub
- **URL:** https://arena.ai/blog/coding-in-agent-mode
- **Publisher:** Arena (official blog), Arena Team
- **Published:** 24 Aug 2026 · **Access date:** 2026-12-04 (**search-verified**)
- **Relevant information:** GitHub coding launch (August 2026); GitHub OAuth connector; "Sandbox-based cloning: We now clone your repo into a sandbox at the start of a session"; diff review panel (last turn / full branch toggles, syntax highlighting); "Git lifecycle support: From cloning to commit, push, and PR creation"; agent "starts reading the codebase, editing files and running commands" after the prompt; first-class GitHub integration (PRs, diffs, commits, merge); code runs "in disposable cloud environments instead of directly on your local machine"; serving ports for previewing and debugging.
- **Supports:** `capabilities.md` C4, C8 · `architecture.md` stage 6 · `experiments/02`, `experiments/05` · `prompt.md` Software Engineering section basis.

## S5. Connect your apps to Arena

- **Page title:** Connect your apps to Arena
- **URL:** https://help.arena.ai/articles/6934758149-connect-your-apps-to-arena
- **Publisher:** Arena Help Center (help.arena.ai)
- **Access date:** 2026-12-04 (**search-verified**)
- **Relevant information:** Connector setup (menu near the message box, Connect, OAuth sign-in, toggle on/off anytime; agent only uses enabled connectors); app list at time of access: GitHub, Google Drive, Google Docs, Google Sheets, Google Slides, Notion, Linear, Gmail, Supabase, Vercel, Dropbox; regional availability may vary.
- **Supports:** `capabilities.md` C9 · `experiments/03` (unavailable-capability scenario setup).

## S6. Introducing Connectors in Agent Mode

- **Page title:** Introducing Connectors in Agent Mode
- **URL:** https://arena.ai/blog/connectors-in-agent-mode
- **Publisher:** Arena (official blog), Arena Team
- **Published:** 27 Oct 2026 · **Access date:** 2026-12-04 (**fetched** — full content read)
- **Relevant information:** 10+ connectors at launch (Vercel, Supabase, Google Drive, Dropbox, Google Workspace, Linear, Gmail, Google Calendar, Notion, GitHub); "a set of purpose-built tools for a service, so it can search, read, and take actions with the same permissions you have"; per-service OAuth; **opt-in per turn** ("A tool is available to the model only when you have connected its service and enabled it for the current turn"); lean context ("loads only the tool definitions it needs"); reliability ("If a service is temporarily unavailable or needs to be reconnected, the agent lets you know and continues working on the rest of your task"); "Connector results go through the same data-loss-prevention and output moderation policies"; connectors free for logged-in users.
- **Supports:** `capabilities.md` C9 · `architecture.md` environment model · `prompt.md` Execution section basis · `experiments/03` chat-02 design.

## S7. Agent Arena: Causal Evaluation of Agents in the Real World

- **Page title:** Agent Arena: Causal Evaluation of Agents in the Real World
- **URL:** https://arena.ai/blog/agent-arena-methodology
- **Publisher:** Arena (official blog)
- **Access date:** 2026-12-04 (**search-verified**)
- **Relevant information:** "Causal tracing" methodology treating the agent as a multi-component system; signals: Confirmed success (approve/disapprove UI), Praise vs. complaint (verbal feedback classification), Steerability (correction landing), Bash recovery (turns to recover from agent-caused bash errors; penalty for giving up), Tool hallucination (referencing a nonexistent tool marks the task failed).
- **Supports:** `capabilities.md` C10, C11 · `methodology.md` §3 confound discussion · `experiments/06` (bash-recovery taxonomy as context) · `prompt.md` Error Recovery / Honesty sections basis.

## S8. Agent Arena Signal Definitions

- **Page title:** Agent Arena Signal Definitions
- **URL:** https://arena.ai/resources/agent-arena-signals
- **Publisher:** Arena (official resources page)
- **Access date:** 2026-12-04 (**search-verified**)
- **Relevant information:** Definitions: Agent Arena Index (Task Completion, Praise vs Complaint, Steerability, Bash Reliability); Alignment Index (Unauthorized Action, False Attribution, Deceptive Completion); Steerability scoring table; Bash Reliability: "A call is a failure when the agent causes the error, such as a mistyped flag, or a bug in a script it wrote. Tests that run correctly but find issues… count as successes. Errors outside the agent's control… don't count for or against the model."
- **Supports:** `capabilities.md` C10 · `methodology.md` §6 observation categories · `experiments/02`/`experiments/06` interpretation guidance · `limitations.md` L3 context.

---

## Supporting Reference Sources (non-Arena)

Used only for standard terminology (Git/pull-request vocabulary) — never as evidence about Arena capabilities.

## R1. About pull requests — GitHub Docs

- **Page title:** About pull requests
- **URL:** https://docs.github.com/en/pull-requests/get-started/about-pull-requests
- **Publisher:** GitHub Docs (docs.github.com)
- **Access date:** 2026-12-04 (**search-verified**)
- **Relevant information:** Canonical definitions of pull requests, base/head branches, review and merge workflow used to keep `experiments/05` and `prompt.md` terminology standard.
- **Supports:** terminology consistency in `experiments/05-github-workflows.md`, `prompt.md` (GitHub Operations), README.

## R2. Git Reference

- **Page title:** Git - Reference
- **URL:** https://git-scm.com/docs
- **Publisher:** Git SCM (git-scm.com, official Git documentation)
- **Access date:** 2026-12-04 (**search-verified**)
- **Relevant information:** Official Git command reference (clone, branch, commit, push, remote) underpinning vocabulary in `experiments/05` and `architecture.md` environment model.
- **Supports:** terminology consistency.

---

## Source Policy

1. Only pages whose existence and content were verified on the access date are listed above.
2. Official Arena sources (S1–S8) are the only evidence for capability claims.
3. Third-party coverage of Arena (press, reviews) was consulted during project orientation but is **not cited as capability evidence**; it may be referenced in future work, clearly labeled as third-party.
4. Broken links: mark `unavailable` with the date discovered; do not delete history, do not substitute assumed content.
5. New sources require the same fields (title, URL, publisher, access date, verification method, relevant information, claims supported) before being cited anywhere in the repository.
