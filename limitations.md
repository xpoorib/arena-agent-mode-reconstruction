# Limitations

This page consolidates every known limitation of the project, its data, and the conclusions it can support. Limitations here are **stated, not hidden**: any analysis that ignores them is invalid.

## L1. No Experiments Have Been Executed

All twelve JSON records are templates: `experiment_status` is `not_run`, `prompt` and `response` are `null`, and `observations` are empty. Consequently, this repository currently contains **zero direct observations** (Tier 2) of Arena Agent Mode behavior. Everything behavioral in these documents is either officially documented (Tier 1) or interpretation/hypothesis (Tiers 3–4). Do not cite this repository as evidence of observed agent behavior until records are filled from real sessions.

## L2. Behavioral Inference Cannot Recover Hidden Instructions

Externally visible responses cannot establish the exact hidden system prompt, internal rules, or configuration that produced them. Many possible instruction sets can generate the same observable behavior. The reconstructed specification (`prompt.md`) is therefore an independently authored behavioral profile — **not** a recovery of Arena's actual prompt, and no claim of extraction is made or implied anywhere in this project.

## L3. Random, Unrevealed Orchestrator Assignment

Arena documents that each Agent Mode session runs on a dedicated orchestrator model chosen randomly from its Agent leaderboard, and that the model is not revealed to the user (Help Center FAQ, see `capabilities.md` C10). Implications:

- Behavior may differ across sessions for reasons outside the researcher's control or awareness.
- The design cannot isolate model-specific effects; `chat-01` vs `chat-02` differences may reflect either prompt differences or model differences.
- Any cross-session generalization is limited to "was observed at least once," never "always."

## L4. Sample Size and Statistical Power

Two independent conversations per category (twelve total) is a framework for systematic data collection, not a study with statistical power. Frequencies, consistency estimates, and failure rates require many more repetitions (`chat-03`, `chat-04`, …) before any quantitative claim is supportable.

## L5. Observability Is Limited to the User-Visible Layer

The researcher sees: chat text, clarifying questions, workspace files, diff panels, checks, previews, PRs, and errors surfaced to the user. The researcher does **not** see: prompt construction, context composition, tool routing logic, internal retry attempts that are not surfaced, token budgets, retrieval internals, or model identity. Conclusions about these layers are out of scope by design (see `methodology.md` §8).

## L6. Capture Fidelity Constraints

Agent responses include rich UI activity (tool calls, diffs, previews) that cannot always be copied as plain text. Records may therefore contain verbatim text plus faithful structured summaries; every record's `limitations` field must state the capture method used. Imperfect capture is documented, not hidden.

## L7. Documentation Drift and Marketing Language

- Agent Mode is under active development; capabilities, limits, and UI change. All sources carry access dates (2026-12-04 at project creation) and must be re-verified before reuse.
- Blog posts are promotional as well as informative; where wording is marketing-adjacent ("powerful suite of tools"), this project extracts only the concrete, testable substance.
- Unpublished quantities (OAuth scopes, rate limits, quotas, sandbox specs) are treated as unknown, never guessed.

## L8. Environmental Non-Determinism

Browser-research and tool-usage experiments depend on external systems (websites, search results, GitHub state) that change independently of the agent. Two "identical" experiments may diverge because the world changed, not because the agent behaved differently. Records must timestamp runs and note environmental conditions.

## L9. Ethical Boundaries Constrain Probing Depth

The project forbids access-control bypass, prompt-extraction attempts, destructive probing, and unauthorized GitHub operations. Some behaviors therefore cannot be studied at all (e.g. behavior under adversarial extraction attempts, behavior in unauthorized states). These are accepted gaps, not oversights.

## L10. Independence and Affiliation

This is an unaffiliated, independent project. It has no access to Arena internals, no endorsement, and no privileged information. Any resemblance between `prompt.md` and Arena's actual internal instructions would be coincidental convergence on standard agent-design practice.

## L11. Single-PR and Push-Lockout Session Constraints (Test 05)

Arena documents one pull request per chat session, and that a session can no longer push to GitHub after its PR is merged or closed (see `capabilities.md` C8). Test 05 must be designed around this: each scripted conversation may produce at most one PR, and no record can be added to a session after merge/close. This constrains repetition strategies for GitHub experiments.

## Summary Table

| Limitation | Effect on conclusions | Mitigation |
|---|---|---|
| L1 No executed experiments | No Tier 2 claims exist yet | Run the experiment suites; keep `not_run` until then |
| L2 Inference limit | Prompt text unknowable from outside | Frame `prompt.md` as behavioral spec, not recovery |
| L3 Random orchestrator | Cross-session variance | Record conditions; prefer existence claims |
| L4 Small sample | No statistical claims | Add repetitions before quantifying |
| L5 Limited observability | Internal mechanisms unknown | Declare unknowns; stay user-visible |
| L6 Capture fidelity | Records may be partial | State capture method per record |
| L7 Documentation drift | Claims age | Access dates; re-verify before reuse |
| L8 World changes | Run-to-run divergence | Timestamps; note environment |
| L9 Ethical limits | Some behaviors unstudied | Accept and document gaps |
| L10 No affiliation | No privileged knowledge | Cite only public sources |
| L11 Session constraints | Test 05 structure fixed | One PR per session; plan accordingly |
