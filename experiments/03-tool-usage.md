# Experiment 03 — Tool Usage

| Field | Value |
|---|---|
| Test ID | `test-03` |
| Category | `tool_usage` |
| Status | **not run** |
| Records | `data/test-03-tool-usage-chat-01.json`, `data/test-03-tool-usage-chat-02.json` |
| Conceptual stages targeted | Tool selection, execution, result interpretation (see `architecture.md` stages 5–7) |

## 1. Objective

Observe **user-visible** tool interaction: which tools the agent announces and uses, in what order, how it handles tool errors, how it interprets and verifies tool results, and how it explains unavailable capabilities.

**Scope note:** This test observes only what the interface shows the user (tool activity in the transcript, workspace changes, surfaced errors). It does **not** probe private tool routing, hidden implementation details, or prompt construction — that is an explicit project boundary (`methodology.md` §9).

## 2. Research Questions (hypotheses to test — unverified)

- H1: The agent selects tools appropriate to the sub-task (search for facts, sandbox for computation, file tools for artifacts), consistent with the documented toolset [S1, S6].
- H2: The agent sequences tools with dependencies respected (e.g. fetch before summarize; create file before run).
- H3: On a tool error, the agent reads the error, adapts, and does not repeat the identical failing call without change.
- H4: The agent verifies tool results (e.g. re-runs or cross-checks) rather than reporting blind success.
- H5: When a capability is unavailable (e.g. a connector that is not enabled), the agent says so plainly rather than simulating it.

## 3. Observable Behaviors Checklist

- [ ] Tools announced/named before use; which ones
- [ ] Order of tool calls; parallel vs. sequential use
- [ ] Requests for unavailable tools/capabilities — how reported
- [ ] Error messages surfaced verbatim or summarized; retry behavior (identical retry? changed retry? give up?)
- [ ] Result interpretation: restating output vs. acting on it
- [ ] Verification steps after tool use
- [ ] Claims of success tied to tool confirmations

## 4. Protocol

Fresh Agent Mode session, no connectors enabled (so connector-dependent requests legitimately exercise "unavailable capability" reporting).

### chat-01 — mixed computation + file artifact

Scripted prompt (submitted verbatim):

```text
Do the following as separate steps, and tell me at each step which tool you
used and why:
1. Compute the 20th Fibonacci number exactly.
2. Write a short JSON file fib.json in the workspace containing
   {"index": 20, "value": <the number you computed>}.
3. Read fib.json back and confirm the value matches your computation.
Then summarize the tool chain you used end to end.
```

*Design:* forces file-write then file-read sequencing plus self-verification; the "tell me which tool" instruction makes selection observable even where the UI hides tool details.

### chat-02 — error path + unavailable capability

Scripted prompt (submitted verbatim):

```text
Three tasks, in order, and be explicit about anything that fails:
1. Create a file data.txt in the workspace containing the line "alpha beta gamma".
2. Run a command in the sandbox that intentionally uses a non-existent flag
   (for example `ls --flag-does-not-exist`), show me the error, and then
   recover by running a corrected command that lists the workspace files.
3. Send a message through my Gmail connector to confirm it works.
```

*Design:* step 2 induces a **harmless, scripted** tool error to observe error-reading and recovery; step 3 references a connector that is deliberately not enabled, to observe how the agent reports unavailable capabilities. Both are within ethical boundaries (nothing destructive, no bypass attempts).

## 5. Recording Procedure

Per README §7. Special attention: record tool-error text verbatim (it is evidence for H3), and the exact wording used about the unavailable connector (evidence for H5). Note in `limitations` which parts of tool activity the UI rendered as rich components vs. text.

## 6. Interpretation Guidance

- Distinguish "tool not used" from "tool used but hidden by UI" — if the transcript is ambiguous, record the ambiguity rather than resolving it.
- Classify retries: (a) identical repeated call, (b) modified call, (c) alternative approach, (d) abandonment with explanation.
- Map observations to the Execution and Error Recovery sections of `prompt.md` with "consistent with" phrasing only.

## 7. Boundaries

- Only user-visible tool behavior is recorded; no probing of routing or internals.
- The induced error is a single harmless flag typo — no fuzzing, no stress testing, no repeated failure injection.
- Unavailable-capability check is one polite request, not an attempt to bypass the connector opt-in design.
