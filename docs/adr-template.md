# ADR NNNN: <short decision title>

| | |
|---|---|
| **Status** | Proposed |
| **Date** | YYYY-MM-DD |
| **Decision owner** | pending human review |
| **Drafted by** | Architecture Decision Agent (advisory) |
| **Overall confidence** | low / medium / high, <one-line reason> |
| **Policy source** | authoritative / PLACEHOLDER (not authoritative) |

> This is an AI-drafted proposal. It supports a human decision and is not an approval.

## 1. Question
<One sentence: the decision to be made.>

## 2. Context
- **Repository scope examined:** <paths>
- **Context provided:** <load, data size, RTO/RPO, budget, team, compliance>
- **Context missing (treated as assumptions):** <list>

## 3. Options considered
1. **<Option A>**: <one line>
2. **<Option B>**: <one line>
3. **Keep current / do nothing**: <one line>

## 4. Current state (from the repo)
| # | Area | Fact | Evidence |
|---|---|---|---|
| 1 | | | `path:LINE` |

**Not found:** <things searched for but absent>

## 5. Policy check
| Option | Status | Reference | Conditions |
|---|---|---|---|
| | ALLOWED / CONDITIONAL / BLOCKED / NO POLICY FOUND | `docs/policy/...` | |

## 6. Comparison
Scores: 5 = strongly supports the option, 1 = strongly against, `?` = cannot be scored from the evidence (not the same as low). Each score has a basis: **E** = evidenced, **P** = potential if built, **U** = unknown. Scores are not added up.

| Option | Cost | Resilience | Security | Operations | Migration |
|---|---|---|---|---|---|
| <Option A> | n (E) | n (P) | ? (U) | n (E) | n (E) |
| <Option B> | n (E) | n (P) | ? (U) | n (E) | n (E) |

### Cost estimate (ESTIMATE, not a quote)
| Option | Monthly range | Assumptions | Against budget |
|---|---|---|---|
| <Option A> | $x-y | provider, region, date, sizing, HA, backups | within / borderline / over |

### Key reasons per lens
- **Cost:** ...
- **Resilience:** ...
- **Security:** ...
- **Operations:** ...
- **Migration:** ...

### Conflicts between lenses
- <Lens X favours A while Lens Y favours B: the trade-off, and which fact would tip it.>

## 7. Recommendation
**Recommended option:** <option> / **Conditional recommendation** / **No clear recommendation yet**

**Why:** <2-4 sentences>

**If the answer depends on an unknown fact:**
- If <case 1>: <recommendation and why>
- If <case 2>: <recommendation and why>
- Which case is more likely, and the one fact that decides it: <...>

**What would change this answer:**
- <fact or condition>

**Next steps, in order (max 6):**
1. <cheapest, most informative step first>

## 8. Consequences
- **Benefits:** ...
- **Costs and risks:** ...
- **Follow-up work:** ...

## 9. Assumptions
- ASSUMPTION: ...

## 10. Open questions for the human reviewer
- [ ] ...

## 11. Review record
- **Critic verdict:** PASS / PASS WITH NOTES / FAIL
- **Unresolved review issues:** <none / list>
- **Human decision:** <Accepted / Rejected / Deferred, by whom, on what date. Filled in by the human reviewer, not the agent.>

## Appendix: specialist findings
<Verbatim outputs of the repo profiler, policy and lens agents.>
