Total budget: 240 s -- Slide 1: 55 s, Slide 2: 65 s, Slide 3: 60 s, Slide 4: 60 s.

---

Slide 1 -- "Finishing is not the same as being right" (55 s)

*Why this matters to you:* a pipeline that runs to completion tells you nothing about whether the model reproduces -- you still need the validation step.

- Most agent tools today are built to **finish** the task; whether the answer is correct is left for you to notice afterwards.
- Published agent benchmarks (GAIA, AgentBench, tau-bench, SWE-bench) show tool reliability and long-horizon consistency are still unsolved -- a field-wide observation, not our measurement.
- In a single flat "think-act-observe" loop the same model writes the work, sets the criteria, and then grades itself -- like reviewing your own paper.
- That is bias carried between calls: the grader inherits the generator's assumptions.

**Hedge:** argued from the literature and our design reasoning; we are not reporting a number here.
**Sell line:** Klea was designed from the opposite starting point -- correctness as something you build in, not hope for.

---

Slide 2 -- "Three jobs, kept apart" (65 s)

*Why this matters to you:* hypothesis generation, running the experiment, and independent analysis are done by different people -- and ideally blinded. Klea applies that division to AI work.

- The agent is split into stages that cannot quietly merge: a planner that only plans, workers that only execute, and an evaluator that only judges (the Planning, Running tools/Reasoning, and Evaluating stages).
- The goal and success criteria are fixed once at planning time and cannot be rewritten by later replanning, so the evaluator's reference is not under the generator's control.
- Every plan step carries an observable success criterion **before** it runs -- a pre-registered outcome, not a post-hoc judgement.
- Checks escalate in strictness: deterministic checks, criterion-against-observation, an independent verifier (optionally a different model), then a human.
- A run can pause for explicit approve/revise, or ask before a tool touches files outside the project -- shipped today.

**Hedge:** the independence principle is design plus literature; we do not yet report comparative numbers (the evaluation harness is not built).
**Sell line:** the evaluator is a separate judge, not the author marking their own homework.

---

Slide 3 -- "Answers anchored in curated sources" (60 s)

*Why this matters to you:* you would not accept a claim without a citation to the primary literature. Neither should your AI assistant.

- **Shipped today:** the retrieval pipeline answers over a curated corpus with citations, always retrieving before answering, with hybrid keyword+semantic search, reranking, and a peer-reviewed-first paper search.
- Curated NeuroML vector stores are already deployed and are the neuroscience validation path (BioFAIR Pathfinder, nml-mcp).
- **Planned for Scientific mode:** retrieval becomes a mandatory stage rather than an optional tool the model may skip -- an unconditional step whose evidence is recorded with the run.
- Provenance and an independent scientific verifier are specified but not yet enforced; answers are labelled unverified until then.
- **Honest present-day behaviour:** a Scientific request with no curated source is *declined with an explanation* rather than answered from memory.

**Hedge:** say explicitly what is shipped (retrieval + curated stores) versus designed and in progress (mandatory grounding, provenance, verification).
**Sell line:** when Klea cannot ground an answer, it says so -- that is the feature, not the gap.

---

Slide 4 -- "Where we are" (60 s)

*Why this matters to you:* you can judge a research tool the way you judge a collaborator -- what does it actually do today, and what is still being built?

- **Works today (in the codebase):** the general coding/task agent -- planning, file/search/shell/web/paper tools, human review gates, cancel and resume, terminal and web interfaces.
- **In progress:** the Scientific mode correctness layer (mandatory grounding, provenance, independent verification) and the task-level evaluation harness to measure correctness and cost.
- **Release:** the packages released so far are the retrieval/util libraries; the agent itself is unreleased. We are *aiming* for a release by the new year.

**Hedge:** klea_agent is explicitly work-in-progress and unreleased, and no release date exists in devdocs/ or CHANGELOG.md -- so the new-year date must be spoken as the team's target, not a documented commitment.
**Close:** we are not claiming a finished product or a benchmark win. We are claiming a design that treats correctness as architecture -- and we would like your neuroscience problems as the test.

---

Claims to avoid (do not assert on stage)

- Any quantitative superiority over flat ReAct loops -- the evaluation harness that would measure it is not built, so no Klea numbers exist.
- "Scientific mode works" or "answers are verified" -- assurance is currently always unverified.
- "Grounding is enforced in the agent today" -- mandatory grounding is designed/decided, not implemented.
- Transfer of the cited benchmark literature to a small local model doing scientific assistance -- the internal literature review's own caveat is "plausible, not proven".

Evidence map

| Claim | Source |
|---|---|
| Agent benchmarks leave tool reliability/long-horizon consistency unsolved | devdocs/system/agent-topology-literature-review.md (F7) |
| Flat ReAct rejected; generator must not control the success reference | ADR-0025, ADR-0035, ADR-0029 inv. 7 |
| Planner / executor / evaluator separation, per-step success criteria, check ladder | devdocs/system/agent-node-contracts.md, devdocs/system/agent-general-path-control-flow.md |
| Human review gates, cancel/resume, tools, TUI + web | CHANGELOG.md, ADR-0046/0051/0007 |
| Retrieval always grounds and cites; hybrid search, reranking, peer-reviewed-first search | ADR-0008, CHANGELOG.md |
| Curated NeuroML stores + neuroscience validation | devdocs/system/c4-system-context.md, docs/index.rst |
| Mandatory scientific retrieval decided but gated | ADR-0036, devdocs/system/stores-domain-search-tool.md section 11.4 |
| Scientific requests declined without a curated source; unverified label | docs/components/agent.rst, agent-node-contracts.md section 5.3 |
| Scientific correctness layer + evaluation harness still open | devdocs/backlog.md ("Scientific mode / correctness / evaluation") |
| Agent unreleased; new-year date unsupported | CHANGELOG.md header |
