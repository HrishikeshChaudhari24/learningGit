# Architecture Decision Agent

A set of GitHub Copilot custom agents that help developers and solution architects reach a well-supported **deployment / architecture decision** (for example "should we use RDS?") using evidence from the repository and the organisation's written policy.

- **Scope:** deployment and architecture only. Not application code.
- **Advisory:** it drafts an Architecture Decision Record (ADR). A human decides.
- **No code:** the whole system is markdown prompt files.

## How it works

```
You ask a question in chat
        │
 arch-orchestrator ── asks once for missing context (docs/context-form.md)
        │
        ├─ 1. repo-profiler   facts about how the repo is deployed
        ├─ 2. policy          checks options against docs/policy/
        ├─ 3. lenses (independent, parallel if the client allows)
        │      cost · resilience · security · operations · migration
        ├─ 4. reconcile       comparison table, conflicts shown, not averaged
        ├─ 5. critic          re-opens cited files, rejects unsupported claims
        └─ 6. ADR saved to docs/adr/NNNN-slug.md  (status: Proposed)
```

Every claim must cite `file:LINE` or be labelled an ASSUMPTION. Missing information is reported as NOT FOUND, and confidence drops when context is missing.

## Layout

| Path | Purpose |
|---|---|
| `.github/copilot-instructions.md` | Shared rules and the standard lens output format |
| `.github/agents/arch-orchestrator.agent.md` | The entry point you talk to |
| `.github/agents/repo-profiler.agent.md` | Fact sheet about the repo |
| `.github/agents/policy.agent.md` | Policy compliance check |
| `.github/agents/{cost,resilience,security,operations,migration}.agent.md` | Specialist lenses |
| `.github/agents/critic.agent.md` | Evidence and reasoning review |
| `docs/adr-template.md` | ADR structure |
| `docs/context-form.md` | Non-repo inputs the agent needs |
| `docs/policy/` | Policy the agent checks against (**placeholders, replace them**) |
| `docs/adr/` | Generated ADRs |
| `docs/evals/` | Test-case template for measuring quality |

## Setup

1. **Replace the placeholder policy files** in `docs/policy/` with your organisation's real policy. Until then every ADR is flagged "Policy source: PLACEHOLDER (not authoritative)".
2. **VS Code settings.** The agent files use the Copilot harness tool aliases per the [VS Code custom agent reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference): `read`, `search`, `edit` and `agent`. The orchestrator lists its subagents in `agents:` (names are case-sensitive and must match each file's `name:`) and needs the `agent` tool. Some VS Code releases also required the setting `chat.customAgentInSubagent.enabled` to let custom agents run as subagents. If a tool name is not recognised in your version, VS Code shows it in the Tools picker; adjust the `tools:` lists. Tool names and fields change between releases, so recheck after upgrades. GitHub.com and the Copilot CLI use a separate schema.
3. **Confirm with your organisation** that custom agents (and subagents) are enabled for Copilot and that the repo content may be used with it.
4. To use the agents in **other repositories**, copy `.github/agents/`, `.github/copilot-instructions.md` and `docs/` into them, or host them at organisation level if your Copilot plan supports organisation-wide agents.

## Using it

1. Open Copilot chat in agent mode and select **arch-orchestrator**.
2. Ask a decision question, for example:
   > Should we use RDS for the orders database or keep PostgreSQL on our own VMs?
3. Answer the context questions (or fill in `docs/context-form.md` first).
4. Read the chat summary, then the ADR in `docs/adr/`.
5. Review the ADR as a human. Update **Decision owner** and the **Human decision** line yourself. The agent never sets the status to Accepted.

## Known limits (be honest with reviewers)

- **Verification is done by a model.** The critic re-opens cited files, but a model can still miss something. For anything important, spot-check the citations yourself.
- **Parallel execution depends on the client.** If subagents run one after another, results are the same but slower.
- **The repo cannot supply traffic, budget, RTO/RPO or team skills.** Without them confidence is low by design.
- **Prices and provider capabilities change.** They are labelled ESTIMATE or "confirm against current documentation".
- **Output format is a template, not an enforced schema.** If drift becomes a problem, add a validation tool (for example an MCP server) later.

## Measuring quality

Before trusting it, test it. Take 5 to 10 past decisions where the real outcome is known, run the agent on the repo as it was then, and use `docs/evals/test-case-template.md` to record how well it matched. Also compare against a single plain Copilot prompt. Keep the multi-agent design only if it measurably does better.

## Suggested next steps

1. Real policy in `docs/policy/`.
2. Pilot with one team and one question type (for example managed vs self-hosted database).
3. Run the evals, tune the agent prompts, repeat.
