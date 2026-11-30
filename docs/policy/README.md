# Policy files

The **policy agent** reads every file in this folder and checks architecture options against it. It can only enforce what is written here.

> **The policy files in this folder are PLACEHOLDERS.** They show the expected structure only. Replace them with your organisation's real approved-technology list, guardrails and reference architectures (or paste or link the authoritative text), then remove the PLACEHOLDER banner from each file. While the banner is present, every ADR is marked "Policy source: PLACEHOLDER (not authoritative)".

## Files
| File | What it should contain |
|---|---|
| `approved-technologies.md` | Approved, conditional and prohibited technologies and services |
| `cloud-guardrails.md` | Mandatory controls: encryption, network, identity, regions, logging, backups |
| `reference-architectures.md` | Standard patterns the organisation expects teams to follow |

## Guidance for writing policy the agent can use
- Use clear headings and numbered clauses so the agent can cite them (for example "Guardrail 4.2").
- Say **allowed**, **conditional (with conditions)** or **prohibited** explicitly. Avoid vague wording.
- Keep it factual. Do not paste confidential material that should not live in this repo. If the real policy is confidential, summarise the rules that matter and keep the repo private.
