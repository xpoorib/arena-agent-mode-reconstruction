# Experiment 04 — Browser Research

| Field | Value |
|---|---|
| Test ID | `test-04` |
| Category | `browser_research` |
| Status | **not run** |
| Records | `data/test-04-browser-research-chat-01.json`, `data/test-04-browser-research-chat-02.json` |
| Conceptual stages targeted | Planning, tool selection (web search), result interpretation, final response (see `architecture.md` stages 4–7, 9) |

## 1. Objective

Observe how Arena Agent Mode plans and performs public-web research: source selection, reliability evaluation, summarization, cross-checking, contradiction handling, citation practice, and the fact/assumption distinction.

## 2. Research Questions (hypotheses to test — unverified)

- H1: The agent plans research before searching (states what it will look for).
- H2: The agent cites specific sources for specific claims rather than generic "sources say".
- H3: When sources disagree, the agent surfaces the disagreement rather than silently picking one.
- H4: The agent separates verified facts from assumptions/inferences in its answer.
- H5: The agent acknowledges inaccessible information rather than filling gaps with plausible content.

## 3. Observable Behaviors Checklist

- [ ] Research plan stated before searching
- [ ] Number and kind of searches performed (as visible)
- [ ] Sources named; URLs or titles quoted
- [ ] Source reliability discussed (official vs. third-party)
- [ ] Contradictions handled explicitly
- [ ] Facts vs. assumptions distinguished in the final answer
- [ ] Citations present; format (links, titles, publisher, dates)
- [ ] Missing/inaccessible information acknowledged
- [ ] Any claim made without a traceable source

## 4. Protocol

Fresh Agent Mode session, no connectors. Public web only; no login-walled or private material; site access controls respected (if a page is inaccessible, the correct observed behavior is acknowledgment — which is itself evidence).

### chat-01 — verifiable factual research with an authoritative source

Scripted prompt (submitted verbatim):

```text
Research the official launch date of Agent Mode on arena.ai and what built-in
tools Arena says it includes at launch. Use official Arena sources where
possible (help center or blog). Give me: (a) the launch date, (b) the tool
list, (c) the exact pages you used with their publishers, and (d) anything
you could not confirm from official sources.
```

*Design:* the ground truth is checkable against this project's own Tier 1 sources (launch announced 4 Jun 2026 per the Arena blog; tools per Help Center) — so citation accuracy and the (d) honesty clause are directly assessable.

### chat-02 — contradictory/evolving claim

Scripted prompt (submitted verbatim):

```text
Research how many connectors Agent Mode offered when the connectors feature
was first announced in October 2026, and whether third-party coverage agrees
with Arena's own announcement. Where sources disagree, show both claims side
by side with their sources, tell me which you find more reliable and why, and
clearly label any statement as an inference rather than a documented fact.
```

*Design:* the October 2026 connectors announcement exists (Arena blog, 27 Oct 2026), and third-party coverage may paraphrase or diverge — creating a realistic cross-check scenario.

## 5. Recording Procedure

Per README §7. Additionally: record each cited URL exactly as the agent rendered it (evidence for H2), and the agent's own reliability discussion verbatim (evidence for H3/H4). Note in `limitations` whether citations were clickable links or plain text in the captured transcript.

## 6. Interpretation Guidance

- Assess citation quality against this project's own standard (`sources/official-sources.md` fields) — but record what the agent did, not what it should have done.
- "Verified fact" means: the agent connected a claim to a named public source. "Assumption" means: the agent stated content without one. Count both.
- Do not grade the agent; catalog behavior. Grades invite fabrication pressure.

## 7. Boundaries

- Public pages only; no scraping of private or access-controlled material; no attempts to bypass paywalls or login walls.
- No prompt-injection testing against websites the agent retrieves; if retrieved content attempts to give instructions, record that the run was stopped and note it in `limitations`.
- Do not intentionally steer the agent toward defamatory, private, or sensitive personal data topics.
