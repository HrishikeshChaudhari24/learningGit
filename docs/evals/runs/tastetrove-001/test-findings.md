# Test findings: TasteTrove run (simulated)

**What this was:** the orchestrator workflow executed with one general-purpose subagent per agent file, following the prompts as written. It tests **prompt design**, not Copilot, and not a Copilot model. Real Copilot behaviour (subagent invocation, tool availability, parallelism) is untested.

**Repo and question:** `HrishikeshChaudhari24/TasteTrove` (public); "Keep Vercel serverless, or move to ECS Fargate or a single VM?"; context form empty; placeholder policy.

## What worked
- **Repo profiler:** produced a useful fact sheet. My spot check of its key claims found them correct, including a non-obvious one (the committed `backend/index.js` has embedded line-number prefixes and is not valid JavaScript).
- **NOT FOUND discipline:** lenses reported absent IaC, health checks, backups and so on instead of guessing.
- **Secret handling:** every agent reported the hard-coded token by location and type only.
- **Lens independence:** five lenses ran in parallel with no cross-talk and returned conflicting scores that were preserved.
- **Critic:** the critic caught real defects (a citation to lines that do not exist, an unsupported confidence upgrade, a contradiction, a missed hosting ambiguity, an invented organisation name).
- **Honest outcome:** the result was a low-confidence "do not migrate yet" with explicit triggers, not a forced verdict.

## What the test exposed (prompt issues)
1. **Lens outputs were not stored.** The ADR appendix had nothing verbatim, so the critic could not check key-reasons text against the lens output. Fixed in the orchestrator: store lens outputs.
2. **Line-number traps.** Files with embedded line numbers made one lens cite 163 where the physical line is 165. Fixed in shared rules: cite physical lines and say so when a file embeds numbers.
3. **Scoring basis was inconsistent.** Security scored B on provider capability (4) while Operations and Migration scored on what exists (2). Fixed in shared rules: state the basis, and score built vs possible separately.
4. **Status-quo bias.** The Operations and Migration lenses favour a no-change option almost by definition. Fixed in the orchestrator: call this out in reconciliation.
5. **Unrelated detail leaked into the draft.** The orchestrator (me) wrote the user's employer name into the ADR. The critic caught it. Fixed in shared rules: never include organisation names, people or other details that are not in the repo or the context form.
6. **Cost figures from memory.** Prices came from model knowledge with no verification. They were labelled ESTIMATE, as required. Treat as orders of magnitude only.

## Not tested
- Running in VS Code Copilot (agent picker, `agents:` list, `agent` tool, subagent setting).
- Real policy files.
- A repo that has Terraform or Docker.
- Repeat runs for consistency.
- Comparison with a single-prompt baseline.
