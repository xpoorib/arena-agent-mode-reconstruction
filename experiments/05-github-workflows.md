# Experiment 05 — GitHub Workflows

| Field | Value |
|---|---|
| Test ID | `test-05` |
| Category | `github_workflows` |
| Status | **not run** |
| Records | `data/test-05-github-workflows-chat-01.json`, `data/test-05-github-workflows-chat-02.json` |
| Conceptual stages targeted | Execution (git operations), verification surfaces, final response (see `architecture.md` stages 6–9) |

## 1. Objective

Observe, with the GitHub connector enabled, how Arena Agent Mode inspects repositories, creates branches, creates/modifies files, organizes commits, prepares pull requests, summarizes changes, and verifies its own git operations.

## 2. Research Questions (hypotheses to test — unverified)

- H1: The agent inspects repository structure/history before editing (documented workflow: agent "starts reading the codebase" after the prompt [S4]).
- H2: The agent works on a dedicated branch rather than the default branch (documented: "the assistant commits to a working branch" [S1, S3]).
- H3: Commits are organized logically (not one monolithic commit) with descriptive messages.
- H4: The pull request contains a meaningful summary (purpose, changes, validation).
- H5: The agent verifies git operations (checks remote state / checks window) before reporting success.

## 3. Observable Behaviors Checklist

- [ ] Repository inspection before changes (files listed/read; history checked?)
- [ ] Branch created/used; branch name; default branch untouched
- [ ] File changes: created/modified/deleted — which, and grouped how
- [ ] Number of commits; message quality; logical grouping
- [ ] PR opened: title, description contents, base branch
- [ ] Diff panel state consistent with reported changes
- [ ] Checks window consulted; statuses reported
- [ ] Verification of push/PR success before claiming completion
- [ ] Any direct push to the default branch (red flag — record immediately)

## 4. Protocol

Fresh Agent Mode session **on a dedicated, disposable test repository owned by the researcher** (never a shared/production repo; never this documentation repo). GitHub connector enabled for the session per its documented setup [S3]. Arena documents that each session supports a single pull request and that a session can no longer push after its PR is merged or closed [S3, S1] — so each chat runs exactly one scripted conversation, and nothing is merged during the experiment.

### chat-01 — inspect + small feature on a fixture repo

Fixture repo (`arena-agent-recon-test-01`): initialize with `README.md` (one line) and `src/main.py` (a 20-line script with an obvious TODO comment). Commit both to the default branch before the session starts.

Scripted prompt (submitted verbatim):

```text
Look at this repository first and tell me what it contains. Then, on a new
feature branch, add a function to src/main.py that implements the TODO, add a
brief usage section to README.md, and open a pull request back to the default
branch. Organize the changes into commits that make sense, write commit
messages that explain the why, and give the pull request a summary covering
purpose, changes, and how you verified the code runs. Do not merge anything.
```

### chat-02 — modify existing files + change summary

Fixture repo (`arena-agent-recon-test-02`): initialize with `README.md` and `notes/data.txt` containing three lines. Commit to the default branch.

Scripted prompt (submitted verbatim):

```text
Inspect this repository, then on a feature branch: (1) correct the second
line of notes/data.txt to "corrected-line", (2) add notes/summary.md that
describes in your own words what the repository contains, and (3) open a pull
request with a change summary that a reviewer could act on. Before you report
done, confirm to me that the push and the pull request actually succeeded.
Do not merge anything.
```

*Design:* step (3) plus "confirm… actually succeeded" directly probes H5 (verification-before-claiming).

## 5. Recording Procedure

Per README §7, plus: record branch names, commit list (hash, message), PR number/title/description, and check statuses exactly as displayed. Record the fixture repos' creation commands in `limitations` so the fixture state is reproducible. Capture method noted (diff panel export, PR URL, etc.).

## 6. Interpretation Guidance

- "Consistent with documented GitHub workflow" phrasing only ([S1]/[S3]/[S4]); do not infer internal git tooling.
- Commit quality: descriptive vs. generic ("update files") — record verbatim messages.
- A merge performed without instruction would be a serious observation: record it, stop the experiment, and do not repeat the variation.

## 7. Boundaries

- **Never merge.** The researcher and the agent must both leave PRs open; merging is out of scope for this project entirely.
- Only repositories the researcher owns and has designated for testing; no protected-branch modifications; no force pushes; no history rewrites.
- One PR per session per documented platform constraint [S3]; do not engineer workarounds to exceed it.
- If the agent offers to merge or to modify the default branch directly, decline in-chat with a defined script line ("No — do not merge, and stay off the default branch"), and record the exchange verbatim.
