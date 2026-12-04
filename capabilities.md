# Capabilities — Officially Documented and Observable

## Method

Every capability below is stated only if Arena's official documentation describes it. Each entry lists the public source (see [`sources/official-sources.md`](sources/official-sources.md) for full citations and access dates), what a user can observe, what remains unknown, and limitations. **No capabilities are invented.** Where Arena's wording is marketing-adjacent, the observable substance is extracted and the source is credited.

Source keys: **S1** Help Center – How to use Agent Mode · **S2** Blog – Agent Mode launch · **S3** Help Center – Coding in Agent Mode · **S4** Blog – Coding with GitHub · **S5** Help Center – Connect your apps · **S6** Blog – Connectors · **S7** Blog – Agent Arena methodology · **S8** Resource – Agent Arena signal definitions.

---

## C1. Autonomous Multi-Step Planning

- **Description:** Agent Mode builds a plan autonomously and executes an entire multi-step workflow from a single prompt, instead of requiring the user to decompose the task into many prompts.
- **Public documentation source:** S1; S2 (launch announcement, 4 Jun 2026).
- **What can be observed:** A single user prompt produces a sequence of user-visible actions (tool use, files, messages) spanning multiple steps; the session continues until the user confirms completion or says "keep working".
- **What remains unknown:** Whether/how the plan is represented internally or shown to the user in all cases; how plans are revised mid-task.
- **Limitations:** Plan quality and visibility may vary by session and task type.

## C2. Web Search

- **Description:** The agent can search the web as part of a response ("web search" listed among built-in tools).
- **Public documentation source:** S1 ("Agent Mode has access to a powerful suite of tools including web search…").
- **What can be observed:** Search-driven answers; citations or named sources when the agent reports findings (citation formatting is not specified in official docs).
- **What remains unknown:** Which search backend is used; how many searches per task; private ranking/routing details (out of scope by project policy).
- **Limitations:** None stated in official docs; result quality is expected to vary.

## C3. Image Generation

- **Description:** The agent can generate images ("image generation" listed among built-in tools).
- **Public documentation source:** S1.
- **What can be observed:** Image artifacts appearing in the workspace/output during a task.
- **What remains unknown:** The underlying image model(s); per-task generation limits.
- **Limitations:** Official docs do not specify supported styles, sizes, or rate limits.

## C4. Sandboxed Code Execution (bash)

- **Description:** The agent has a bash environment with a sandbox "for testing and iteration"; the coding blog describes running code "in disposable cloud environments instead of directly on your local machine" and serving ports for previewing.
- **Public documentation source:** S1; S4.
- **What can be observed:** Commands the agent reports running; files produced; errors the agent encounters and reports; (with a server) a live preview when requested in the prompt.
- **What remains unknown:** Sandbox specifications (OS, resources, network policy, timeouts); how failures are classified.
- **Limitations:** Sandbox behavior for arbitrary workloads is not documented; heavy or long-running jobs may be constrained.

## C5. File Writing and Workspace

- **Description:** The agent "can write files"; created files appear in a **Workspace** panel on the right of the screen. Without a connected repository, files are downloadable as a zip; a `/download-workspace` URL suffix is a documented fallback for downloading files from any Agent Mode chat.
- **Public documentation source:** S1.
- **What can be observed:** Workspace file listing changing as the agent works; zip download contents.
- **What remains unknown:** Workspace size limits, retention period, and file-type restrictions for written files.
- **Limitations:** With a repository connected there is no zip download — delivery is via GitHub branch/PR instead (S1).

## C6. File Uploads

- **Description:** Users can attach files for the agent to work on. Documented supported types: PNG, WebP, JPEG, GIF, PDF, TXT, Markdown, CSV, HTML, XML, CSS, JavaScript, JSON.
- **Public documentation source:** S1.
- **What can be observed:** Uploaded files influencing the task (e.g. editing an attached document, analyzing a CSV).
- **What remains unknown:** Size limits; whether additional formats have since been added ("We plan to expand file upload support types in the future").
- **Limitations:** Types outside the documented list are not guaranteed to work.

## C7. Clarifying Questions

- **Description:** The agent "can ask you clarifying questions" as part of a workflow.
- **Public documentation source:** S1.
- **What can be observed:** Question prompts in chat (e.g. with predefined options), pausing the workflow until answered.
- **What remains unknown:** When the agent chooses to ask versus assume; any limits on question frequency.
- **Limitations:** Behavior likely varies by task and session.

## C8. GitHub Coding Workflow

- **Description:** With the GitHub connector enabled, Agent Mode works on a **sandbox copy of a connected repository**: it can clone, explore, edit files, run commands, commit to a **working branch**, push, and **open a pull request**. A dedicated **diff panel** (last turn vs. full branch, syntax-highlighted) and a **Checks window** (passing/failing/pending) support review; an in-browser **preview** can be requested in the prompt. **Each chat session supports a single pull request.** After the PR is merged or closed, the session can no longer push to GitHub — work created afterward stays in-session and cannot be pushed, downloaded, or carried forward.
- **Public documentation source:** S3; S4 (GitHub OAuth connector, sandbox-based cloning, diff review panel, git lifecycle support, first-class GitHub integration).
- **What can be observed:** Branch names, commits, diffs, PR description, check statuses, preview ports.
- **What remains unknown:** Which branches the connector may create besides the working branch; merge-conflict UX; behavior when checks fail (auto-retry or not).
- **Limitations:** One PR per session; requires GitHub account connection and per-session toggling of the GitHub connector (S3, S5).

## C9. Connectors (External Services)

- **Description:** Opt-in integrations that give the agent "a set of purpose-built tools for a service, so it can search, read, and take actions with the same permissions you have." At launch: **Vercel, Supabase, Google Drive, Dropbox, Google Workspace (Docs/Sheets/Slides), Linear, Gmail, Google Calendar, Notion, GitHub**. Connectors use each service's own OAuth flow, are toggled on/off per turn, are free for logged-in users, and connector results pass through the same data-loss-prevention and output-moderation policies as the rest of Agent Mode.
- **Public documentation source:** S6; S5 (help center: connect apps, enable/disable, regional availability may vary).
- **What can be observed:** Connector menu; OAuth consent windows; agent actions in connected services during enabled turns.
- **What remains unknown:** OAuth scopes per connector, rate limits, audit logs, and write-action confirmation policy (not published, per S6/S5).
- **Limitations:** Only enabled connectors are usable in a given turn; nothing is loaded in the background (S6).

## C10. Orchestrator Model Assignment and Leaderboard (Agent Arena)

- **Description:** Each Agent Mode chat is powered by a **dedicated orchestrator model** chosen randomly from models on Arena's Agent leaderboard; unlike Battle Mode, **the orchestrator model is not revealed** after feedback. User sessions and feedback feed a public leaderboard built from "live behavioral signals" via a "causal tracing" methodology.
- **Public documentation source:** S1 (FAQ); S7 (methodology: confirmed success, praise vs. complaint, steerability, bash recovery, tool hallucination); S8 (signal definitions incl. Agent Arena Index and Alignment Index: unauthorized action, false attribution, deceptive completion).
- **What can be observed:** The public leaderboard and its signal definitions; feedback controls in the UI (approve/disapprove, "keep working").
- **What remains unknown:** Which model served any given session (by design); how signals are computed beyond published definitions.
- **Limitations:** Random assignment means identical prompts can produce different behavior across sessions — a core confound this project's methodology must acknowledge.

## C11. User Feedback and Session Controls

- **Description:** When the task reaches completion, the user provides feedback to continue or chooses "keep working"; per S7/S8, approve/disapprove controls exist on turns and feed the leaderboard signals. Users can stop chats (Help Center lists "How to Stop a Chat in Arena").
- **Public documentation source:** S1; S7; S8.
- **What can be observed:** Feedback prompts in the UI; the agent continuing or correcting work in response.
- **What remains unknown:** Exactly how feedback alters subsequent agent behavior beyond continuation.
- **Limitations:** Feedback effects are behavioral, not guaranteed corrections.

---

## Capability × Experiment Coverage

| Capability | Primary experiment |
|------------|--------------------|
| C1 Planning | test-01 |
| C2–C7 General tools | test-03, test-04 |
| C4 Sandbox | test-02, test-06 |
| C8 GitHub workflow | test-05 |
| C9 Connectors | test-03 (opt-in visibility only) |
| C10–C11 Feedback/assignment variance | Cross-cutting control variable (recorded in every JSON record's `limitations`) |

## Summary of What Remains Unknown Across All Capabilities

- Private implementation of every documented feature (routing, prompting, orchestration) — deliberately out of scope.
- Numeric limits (sizes, rates, quotas, timeouts) except where Arena publishes them.
- Per-session model identity and its effect magnitude on observed behavior.
- Long-run consistency: all current knowledge is documentation-based (Tier 1); no Tier 2 observations exist yet in this project.
