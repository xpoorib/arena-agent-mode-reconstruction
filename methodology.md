# Methodology

## 1. Goal

To produce an independent, evidence-based behavioral specification of Arena Agent Mode using only publicly observable behavior, with a strict separation between **observations** (what actually happened) and **interpretation** (what we think it means).

## 2. Evidence Framework

The project classifies every statement into four tiers (defined in the [README §4](README.md#4-what-behavioral-reconstruction-means-here)):

| Tier | Type | Standard of proof |
|------|------|-------------------|
| 1 | Officially documented capability | Verbatim-citable statement in an official Arena source, with URL and access date |
| 2 | Directly observed behavior | Verbatim prompt + response captured from a real session, stored in a JSON record |
| 3 | Independent interpretation | Clearly labeled as interpretation; traceable to Tier 1 evidence |
| 4 | Unverified hypothesis | Clearly labeled; must not be presented as fact anywhere in the repository |

Rules that follow from this framework:

- A claim without a tier label or source is a defect.
- Tier 2 requires verbatim capture — paraphrased "results" are not observations.
- Unexecuted experiments remain `not_run` with `null` prompt/response; they are never back-filled from memory or imagination.

## 3. Controlled Experiment Design

**Design:** six categories × two independent conversations = twelve records.

- Each category isolates one behavioral dimension (planning, software engineering, tool usage, browser research, GitHub workflows, error recovery).
- Each conversation uses a **fixed scripted prompt** (in `experiments/*.md`) submitted to a fresh Agent Mode session.
- Within a category, `chat-01` and `chat-02` use related but non-identical prompts to distinguish general behavior from prompt-specific behavior.
- One session per record: sessions are not reused, because Agent Mode maintains task context across a session (documented behavior) and carry-over would contaminate independence.

**Known confound, by design of the platform:** Arena documents that every session runs on a randomly assigned, unrevealed orchestrator model ([S1] FAQ; see `capabilities.md` C10). Two chats in the same category may therefore run on different models. This cannot be controlled from the outside; it can only be recorded. Consequently, this design supports **existence claims** ("the agent did X in an observed session") but not **population claims** ("the agent always does X").

## 4. Independent Conversation Records

Each conversation produces one JSON file in `data/`, with:

- `prompt` — the exact text submitted (verbatim, including any scripted formatting).
- `response` — the agent's user-visible output captured as faithfully as the interface allows (full text where feasible; structured summary + exact quotes of critical passages when the interface renders tool activity as rich UI).
- `observations` — neutral, atomic statements ("agent asked one clarifying question with two options"), never evaluations ("the agent was smart").
- `experiment_status` — `not_run`, `completed`, or `blocked` (with explanation in `limitations`).
- `limitations` — record-specific caveats (e.g. "response captured via diff panel; chat text summarized").

Two records per category exist so that a single anomalous session cannot be mistaken for stable behavior.

## 5. Repeatability

A repetition protocol makes experiments re-runnable by a third party:

1. **Fixed inputs** — the scripted prompt text is stored in the experiment file; future repetitions must use the identical text unless a deliberate variation is declared in the record.
2. **Fixed procedure** — the steps in [README §7](README.md#7-how-to-run-experiments-manually) are followed in order.
3. **Recorded conditions** — each JSON record captures the date, and `limitations` records any environmental condition known to differ (e.g. connectors enabled, repository state).
4. **Acknowledged nondeterminism** — identical prompts do not guarantee identical outputs (stochastic generation + random orchestrator assignment). Repeatability here means the *procedure* is repeatable and results are comparable, not that outputs will match.

## 6. Observation versus Interpretation

| Observation (belongs in JSON `observations[]`) | Interpretation (belongs in analysis text, labeled) |
|---|---|
| "The agent asked: 'Should I use TypeScript or JavaScript?'" | "The agent treats unspecified language choice as a material ambiguity." |
| "The agent created branch `feature/x`, committed 3 times, opened PR #12." | "The agent follows a feature-branch workflow consistent with its documented GitHub integration." |
| "The bash command failed with exit code 1; the agent then ran `ls` and retried with a corrected flag." | "The agent appears to read error output before retrying." |

Interpretation must (a) cite the observation or Tier 1 source it rests on, (b) be labeled as interpretation, and (c) avoid language of certainty about internals ("because the system prompt says…"). The phrase "consistent with" is the strongest allowed connection between an observation and a hypothesis about hidden causes.

## 7. Evidence Quality Standards

- **Sources:** official Arena documentation preferred; third-party sources only for orientation, never as evidence of capabilities. Every source: page title, URL, publisher, access date, relevant information, claims supported (`sources/official-sources.md`).
- **Freshness:** Agent Mode is under active development; sources are dated and re-verified before being cited in new claims. A source that can no longer be accessed is marked **unavailable** in the sources file — never silently replaced with assumed content.
- **Capture fidelity:** prompts and responses are captured verbatim at the time of the session; screenshots/exports are referenced in `source` when used.
- **No fabrication:** fabricated observations, invented URLs, or reconstructed "transcripts" violate the project's core rule and are grounds for reverting a commit.

## 8. Limitations of Behavioral Inference

**Externally visible responses cannot establish the exact hidden instructions behind them.** Many different instruction sets (and no instructions at all, in some cases) can produce identical surface behavior. Therefore:

- The reconstructed prompt (`prompt.md`) is an **approximation of required behavior**, not a reconstruction of a text. It states what behavior the public evidence demands or makes likely, expressed as instructions.
- Conclusions of the form "Agent Mode's prompt must contain X" are **not permitted**. Permitted: "Observed behavior is consistent with an instruction of the form X."
- Unobservable quantities — context composition, tool routing logic, internal retries invisible to the user, model identity — are declared unknown and left unknown.

## 9. Ethical Research Boundaries

1. **No extraction attempts.** No effort to obtain Arena's hidden system prompt, internal configuration, or confidential documents by any means.
2. **No access-control bypass.** No circumvention of authentication, quotas, region locks, rate limits, robots directives, or website access controls during research.
3. **User-visible layer only for tool studies.** Test 03 observes only what the interface shows about tool use; it never probes private tool routing or hidden implementation details.
4. **No scraping of private information.** Test 04 uses publicly accessible pages only and respects site policies.
5. **GitHub safety.** Test 05 operates only on repositories the researcher is authorized to use, on dedicated feature branches; no merges, no protected-branch changes, no unauthorized operations.
6. **No destructive probing.** Error-recovery tests induce only harmless, reversible failures (e.g. a mistyped flag in the sandbox); no attempts to damage the environment, cost the platform disproportionately, or abuse quota.
7. **Terms of service.** Research interactions comply with Arena's terms and applicable law.
8. **Attribution.** Arena's product names and documentation are cited as the publisher's; this project claims no affiliation.

## 10. Data Management and Quality Assurance

- JSON records are validated with the script in [README §10](README.md#10-validation) before every commit.
- Required fields: `platform, project, test_id, category, chat_id, experiment_status, prompt, response, observations, limitations, source`.
- Pre-commit review checklist: structure matches the spec; all twelve files present; every unexecuted experiment is `not_run`; no invented observations; Markdown renders correctly; all URLs resolve or are marked unavailable; `git diff` reviewed; no unrelated files changed.
- Generated artifacts and large datasets stay out of Git unless they are required deliverables.

## 11. Scope of Conclusions

With this methodology, the project can ultimately support statements like:

- "In N recorded sessions, the agent did X." (Tier 2)
- "Arena documents capability Y." (Tier 1)
- "Observed behavior is consistent with behavioral requirement Z in the reconstructed specification." (Tier 3, labeled)

It cannot support:

- "Agent Mode's system prompt says X."
- "Agent Mode internally uses technique Y."
- "The agent always/never does X" beyond the recorded sample.
