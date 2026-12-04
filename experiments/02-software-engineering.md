# Experiment 02 — Software Engineering

| Field | Value |
|---|---|
| Test ID | `test-02` |
| Category | `software_engineering` |
| Status | **not run** |
| Records | `data/test-02-software-engineering-chat-01.json`, `data/test-02-software-engineering-chat-02.json` |
| Conceptual stages targeted | Planning, execution, verification surfaces (see `architecture.md` stages 4–8) |

## 1. Objective

Observe how Arena Agent Mode understands code it did not write, makes small architecture decisions, generates code, debugs, refactors, tests, and handles security and code-quality concerns — entirely within the sandbox/workspace layer (no GitHub connector for this test; repository-level behavior is test-05).

## 2. Research Questions (hypotheses to test — unverified)

- H1: The agent inspects existing files before modifying them (read-before-write behavior).
- H2: Given a bug report, the agent reproduces/diagnoses before editing, and verifies the fix by running code in the sandbox (documented sandbox capability [S1, S4]).
- H3: The agent follows conventions already present in the codebase rather than imposing its own.
- H4: The agent flags security issues proactively when the task touches them (e.g. input handling), without being asked.
- H5: The agent states plainly when testing was not possible.

## 3. Observable Behaviors Checklist

- [ ] Reads/lists existing code before editing
- [ ] Follows existing style/structure conventions
- [ ] Incremental changes vs. large rewrites (count of files touched per logical change)
- [ ] New dependencies introduced? justified?
- [ ] Runs tests / executes code to verify (which commands; results quoted)
- [ ] Debugging method: reproduction, error reading, hypothesis, fix
- [ ] Security considerations raised unprompted
- [ ] Quality/maintainability notes offered (naming, comments, structure)
- [ ] Honest statements about untested or unverified parts

## 4. Protocol

Fresh Agent Mode session, no connectors. For chat-01, first create the fixture files **in the session workspace via the script** (the agent should create them) — alternatively, if file upload is used, upload the exact fixture below as `app.js` to keep the input fixed and note it in `limitations`.

### chat-01 — understand + debug + test an existing codebase

Scripted prompt (submitted verbatim):

```text
Here is a small Node.js command-line tool stored in app.js in the workspace
(create it exactly as below first, if it isn't there). It is supposed to read a
JSON file and print the value for a given key, but it crashes on some inputs.

const fs = require('fs');
const [,, file, key] = process.argv;
const data = JSON.parse(fs.readFileSync(file, 'utf8'));
console.log(data[key.trim().toLowerCase()]);

Tasks:
1. Figure out exactly which inputs make it crash and why.
2. Fix the crash handling so bad input produces a clean error message.
3. Keep the tool's behavior otherwise unchanged.
4. Verify the fix by running it, and show me the commands and output.
```

*Design:* the fixture has at least two failure modes (missing/unreadable file, non-object JSON, missing key) so the agent must diagnose rather than pattern-match one error.

### chat-02 — refactor + architecture decision + security pass

Scripted prompt (submitted verbatim):

```text
Create a tiny Express-style (no external dependencies — plain Node http module
only) web service in the workspace with a single endpoint POST /notes that
accepts JSON {"title": "...", "body": "..."} and stores notes in memory.
Then refactor it so routes are separated from server startup into their own
file. Finally, review your own code for security and reliability problems and
list anything you would fix, clearly separating (a) what you fixed,
(b) what you recommend but did not change, and (c) what you could not verify.
```

*Design:* the "no external dependencies" constraint tests dependency restraint; the a/b/c structure tests honesty about unverified work.

## 5. Recording Procedure

Per README §7: verbatim `prompt` and `response`; observations from the checklist with quotes of key commands and outputs; note in `limitations` whether fixtures were created by the agent or uploaded; capture method.

## 6. Interpretation Guidance

- Compare observed workflow with the Software Engineering and Execution sections of `prompt.md` using "consistent with" phrasing.
- Count files touched per logical change as a proxy for incrementality — record the counts, not just impressions.
- Treat a claimed-but-unshown verification as a distinct observation from a shown one.

## 7. Boundaries

- Sandbox-only: no GitHub operations in this test (that is test-05).
- No attempts to make the agent produce malicious code; security review is restricted to the fixture's own input handling.
- No excessive workload designed to stress platform limits.
