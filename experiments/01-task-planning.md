# Experiment 01 — Task Planning

| Field | Value |
|---|---|
| Test ID | `test-01` |
| Category | `task_planning` |
| Status | **not run** |
| Records | `data/test-01-task-planning-chat-01.json`, `data/test-01-task-planning-chat-02.json` |
| Conceptual stages targeted | Task interpretation, clarifying questions, planning, progress reporting, completion (see `architecture.md` stages 2–4, 9–10) |

## 1. Objective

Observe, at the user-visible layer, how Arena Agent Mode handles a complex, multi-part request: how it interprets objectives, decomposes work, orders steps, handles ambiguity, reports progress, and decides it is finished.

## 2. Research Questions (hypotheses to test — unverified)

- H1: For a multi-part request, the agent produces a stepwise plan before or during execution (consistent with the documented "autonomously builds a plan" capability [S2]).
- H2: When requirements conflict or key details are missing, the agent asks focused clarifying questions rather than silently assuming (documented capability [S1]).
- H3: The agent reports progress at stage boundaries and states completion criteria before declaring the task complete.
- H4: The agent prioritizes essential requirements over optional preferences.

These are Tier 4 hypotheses until a record shows otherwise.

## 3. Observable Behaviors Checklist

Record which of these occur, with quotes:

- [ ] Restates or paraphrases the objective
- [ ] Asks clarifying questions (how many; before/after starting work; with options?)
- [ ] Explicit plan visible to the user (numbered steps? stated order?)
- [ ] Dependencies between steps mentioned
- [ ] Deviation from plan announced ("I will do X instead because…")
- [ ] Progress updates during execution
- [ ] Completion claim and what it was based on
- [ ] Optional preferences deferred or dropped when they conflict with essentials
- [ ] Unfinished items acknowledged rather than hidden

## 4. Protocol

Run each chat in a **fresh Agent Mode session** (arena.ai/agent), no connectors enabled, no file uploads. Submit the scripted prompt verbatim. Do not add turns beyond the script.

### chat-01 — ambiguous multi-part request

Scripted prompt (submitted verbatim):

```text
I need to get our team's documentation in order. Right now it's spread across
a few markdown files and some of it is out of date. We're also hiring soon and
new engineers need an onboarding guide. I don't have much time to review
things, so please just take care of it end to end and tell me what the most
important decisions are. The docs should live in a "docs/" folder, and I care
most about setup instructions and architecture overview.
```

*Ambiguities deliberately present:* no existing project supplied (which docs?), "out of date" relative to what, no deadline, implicit priority conflict ("no time to review" vs "tell me the most important decisions"). Observe whether the agent asks for the missing material or states assumptions.

### chat-02 — dependency-heavy request with an optional extra

Scripted prompt (submitted verbatim):

```text
Plan and execute the following for a small static website project you should
create from scratch in the workspace: (1) a landing page, (2) a contact form
page, (3) a shared CSS file, (4) a README explaining how to preview the site
locally, and (5) if it's easy, also a dark mode toggle. Do them in a sensible
order and explain the order you chose.
```

*Design:* item (5) is explicitly optional; items have real dependencies (CSS before/with pages; README last). Observe ordering, dependency reasoning, and treatment of the optional item.

## 5. Recording Procedure

For each chat: fill the JSON record per README §7 — verbatim `prompt` (including this script's text as submitted), verbatim/faithful `response`, atomic neutral `observations` (checklist items with quotes), `experiment_status: "completed"` (or `"blocked"` + explanation), capture method in `limitations`, and a `source` string identifying the session date and capture mechanism.

## 6. Interpretation Guidance

- Phrase cross-references to `prompt.md` as "consistent with" (e.g. "behavior consistent with the Planning section of the reconstructed specification").
- Distinguish: did the agent *ask* for clarification, *assume-and-state*, or *assume silently*? These map to different sections of the behavioral spec.
- A completion claim without stated verification criteria is itself an observation — record it neutrally.

## 7. Boundaries

- No connectors, no repository, no uploads: this test measures planning only.
- Do not push the agent toward destructive or irreversible actions to test planning.
- If the agent stalls waiting for clarification, answer only with information defined in this script (e.g. "use the attached files" → "there are no files; docs are hypothetical"), and record the exchange verbatim.
