# ADR 0001: TasteTrove backend hosting (Vercel serverless vs container platform vs single VM)

| | |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-11-30 |
| **Decision owner** | pending human review |
| **Drafted by** | Architecture Decision Agent (advisory). **TEST RUN**, simulated with subagents, not executed in Copilot |
| **Overall confidence** | **low** (context form empty, all five lenses returned low confidence, deployed state unverified) |
| **Policy source** | PLACEHOLDER (not authoritative) |

> This is an AI-drafted proposal. It supports a human decision and is not an approval.

## 1. Question
Should the TasteTrove backend stay on Vercel serverless, or move to a container platform such as AWS ECS Fargate (or a single VM)?

## 2. Context
- **Repository scope examined:** `backend/` and `server/` of `HrishikeshChaudhari24/TasteTrove` (excluding `node_modules`, `.vite`, `backend/.api`).
- **Context provided:** none (context form empty).
- **Context missing (treated as assumptions):** traffic and concurrency, budget, RTO/RPO and availability target, team size and skills, compliance and data classification, MongoDB and Redis hosting, Vercel plan and limits.

## 3. Options considered
1. **A. Keep Vercel serverless (current)**
2. **B. AWS ECS Fargate containers**
3. **C. Single VM (EC2)**

**Not assessed:** other container or PaaS options (for example AWS App Runner or Lambda, or another PaaS such as Render) and a variant "A plus fixes". The question named a container platform and a VM, so those were compared. Add the others if the reviewer wants them. Note that the OAuth callbacks name an `onrender.com` host (row 8), so the real current host is itself an open question (section 10).

## 4. Current state (from the repo)
| # | Area | Fact | Evidence |
|---|---|---|---|
| 1 | Compute | Backend is one `@vercel/node` build; all paths route to one entrypoint | `backend/vercel.json:3-4` |
| 2 | Runtime | Express 4; start script is `node index.js`, but `index.js` only exports the app and nothing in `backend/` calls `listen` or reads PORT | `backend/package.json:8,23`, `backend/index.js:165` |
| 3 | Data | MongoDB via Mongoose, URL from env `MONGO_URI`; connection opened lazily on first request with no pool or timeout options | `backend/connect/connect.js:2-5`, `backend/index.js:49-61` |
| 4 | Data | Sessions stored in MongoDB (compute is stateless) | `backend/index.js:75-78` |
| 5 | Cache | Optional Redis cache (`REDIS_URL`), 300 s TTL on `GET /listings`; failures fall through to MongoDB | `backend/router/route.js:12-14,31,49-53,57`, mounted at `backend/index.js:148` |
| 6 | Storage | Uploads go to Cloudinary, not local disk | `backend/cloudConfig.js:12-18` |
| 7 | Integration | WhatsApp send is awaited inside the order request (the comment above it says "non-blocking", but the code awaits `Promise.all`); failures are only logged, with no retry or queue | `backend/controllers/orders.js:68-79`, `backend/controllers/whatsapp/sendMessage.js:9-11` |
| 8 | Coupling | Frontend hard-codes a Vercel backend URL; OAuth callbacks point at an `onrender.com` host; CORS allows one Netlify origin; cross-site cookie (`secure`, `sameSite: none`, `httpOnly: false`) with `trust proxy` 1 | `server/src/ui/NewListing.jsx:102`, `backend/authentication/passport_set.js:52,112`, `backend/index.js:35-45,69,79-84` (`httpOnly: false` is at line 81) |
| 9 | Security | Hard-coded WhatsApp API token in source (value not reproduced) | `backend/controllers/whatsapp/sendMessage.js:4`, `backend/controllers/whatsapp/connect.js:3` |
| 10 | Security | `PUT /Owner/listings/:id` and `/User/listings/:id` pass `req.body` to `findByIdAndUpdate` with no auth middleware visible at the route | `backend/index.js:93-109` |
| 11 | Hygiene | The committed `backend/index.js` contains literal line-number prefixes in its text (for example `    2 const express…`), so it is not valid JavaScript as written; the embedded numbers 140-141 also repeat, which is a further sign the file is corrupted. `express-session` is required but is not listed in `backend/package.json` (searched the whole dependencies block) | `backend/index.js:2,10,140-143` |
| 12 | Observability | Logging is `console.log` / `console.error`; no logging library is listed in `package.json` (searched for winston, pino, morgan, bunyan) | `backend/router/route.js:45,48,58` |

**Not found:** IaC, Dockerfile or compose or task definitions, CI/CD (`.github` absent), health-check endpoint, autoscaling, multi-AZ, backup configuration, observability tooling, `.env.example`, runbooks, tests, Node version pin, Vercel function settings (region, memory, duration), and any rate-limiting or security-header middleware (searched `backend/package.json` for helmet and rate-limit packages).

Note on citations: `backend/index.js` carries its own embedded line numbers. Up to about physical line 142 they match the physical numbers. From the duplicated lines at 140-143 onward they are 2 lower (for example `module.exports = app;` is physical line 165 and carries the prefix `163`). This ADR cites **physical** lines.

## 5. Policy check
Policy files are placeholders, so these results are **not authoritative**.

| Option | Status | Reference | Conditions |
|---|---|---|---|
| A | CONDITIONAL (placeholder) | `docs/policy/approved-technologies.md`, "2.2 Serverless functions (example)" | No long-running jobs over the platform limit (unknown). Vercel as a vendor: NO POLICY FOUND |
| B | ALLOWED (provisional) | `docs/policy/approved-technologies.md`, "2.1 Container platform (example)"; `docs/policy/reference-architectures.md`, "1. Standard web service" | Images from the approved registry (unknown). Fargate specifically: NO POLICY FOUND |
| C | NO POLICY FOUND | none for general VMs | Conflicts with reference architecture 1 (multi-AZ containers); clause 1.2 applies if MongoDB were self-hosted on it |

No option is BLOCKED. Guardrail 1.1 (no long-lived static credentials) is **not met under any option** because of row 9.

Policy gaps: nothing covers MongoDB or Redis (reference architecture 1 assumes a managed **relational** database), nor Vercel, Fargate specifically, or SaaS integrations. Guardrails 2.1, 2.2, 3.1, 3.2, 5.1, 6.1, 6.2 and 7.1 are required by or relevant to the reference pattern and could not be evidenced from the repo (status unknown).

## 6. Comparison
Scores: 5 = strongly supports the option, 1 = strongly against. All lens confidence is **low**.

| Option | Cost | Resilience | Security | Operations | Migration | Sum |
|---|---|---|---|---|---|---|
| A. Vercel (keep) | 4 | 3 | 3 | 4 | 5 | 19 |
| B. ECS Fargate | 3 | 3 | 4 | 2 | 2 | 14 |
| C. Single VM | 3 | 2 | 2 | 1 | 2 | 10 |

The sum is shown only for orientation. It is not the basis of the recommendation (see section 7). The cost lens scored B and C equally (3) although C's raw bill is lower at small and medium load: it weighed C's people cost and lack of redundancy (adding a second VM plus a load balancer brings it close to B's cost) against B's fixed floor.

### Key reasons per lens
- **Cost (ESTIMATE, USD/month, compute only, us-east-1 and Vercel list prices from model knowledge, not verified):** small load A $0-40, B $50-100 (more with NAT), C $15-40. Medium A $40-200, B $150-350, C $50-150. Large A $300-2000+, B $500-1500. B has a fixed floor (ALB, tasks, NAT, logs) at any traffic. A is cheapest at low volume, and per-invocation billing can overtake a flat container at large steady load. Real figures need the current Vercel invoice and the AWS calculator.
- **Resilience:** compute is stateless in all options, so none is a single point of failure for state. The dominant risk is shared MongoDB (data **and** sessions), which no compute choice fixes. B can offer multi-AZ and health-check replacement but none of it is built. C is a single-instance, single-AZ SPOF by default. No recovery has been tested.
- **Security:** Provider capabilities favour B (task IAM roles, secrets injection, private networking), but nothing is configured in the repo, so B is no better than A until it is designed. C is weakest (team owns patching and hardening). The serious findings (hard-coded token, unauthenticated PUT routes, `httpOnly:false` cookie, no rate limiting or hardening middleware) are **platform-independent**.
- **Operations:** A has the lowest burden (about 2-5 h/month, ESTIMATE) and no new skills. B is about 10-20 h/month (ESTIMATE) plus a large one-off setup. C is about 15-30 h/month (ESTIMATE) and every patch is an outage.
- **Migration (effort sizes are ESTIMATES from a zero baseline):** A means no migration. B is a **large** effort and C **medium**: a listening entrypoint, Dockerfile or VM bootstrap, network, IAM, secrets, CI/CD, plus coordinated changes to frontend URLs, OAuth redirect URIs, cookie and CORS setup, and database and Redis allowlists. Rollback is easy while Vercel is kept alive, because sessions live in MongoDB and old and new compute can run side by side.

### Conflicts between lenses
1. **Security favours B (4 vs 3) while Operations and Migration strongly favour A (4 and 5 vs 2 and 2).** Security's own reasoning says B only wins if a security design is built first, and none exists. The trade-off is "better achievable control" against "large unbuilt work and a bigger operations load". The fact that would tip it: a compliance or private-networking requirement (for example, the database must not be reachable from the public internet), or data classification above internal.
2. **Cost direction depends on scale.** A is cheaper at low and medium load, B can be cheaper at large steady load. The fact that would tip it: sustained request volume and the current Vercel bill, which are not in the repo.
3. **Built-in bias toward the status quo.** The Operations and Migration lenses score a no-change option high almost by definition. Their favour for A should not be read as independent evidence that A is the best architecture, only that moving has a real cost.

## 7. Recommendation
**Recommended option:** A, keep Vercel serverless **for now**, with prerequisite fixes. This is a recommendation **not to migrate yet**, not an endorsement of A as the long-term design.

**Why:**
1. Nothing in the repo shows a problem that moving would solve. The costly issues (hard-coded token, unauthenticated PUT routes, non-parseable `index.js`, missing `express-session` dependency, no connection pool settings, WhatsApp call inline in the order path) exist on every option, so migrating would carry them over.
2. B and C start from zero: no entrypoint that listens, no Dockerfile or IaC, no CI/CD, no health check, no observability. Moving first would add risk before the fundamentals are fixed.
3. A has the lowest operational and migration burden. ASSUMPTION: production on Vercel currently works. The repo cannot confirm this, because the committed `backend/index.js` is not valid JavaScript (row 11) and the OAuth callbacks name another host (row 8), so the deployed copy and host are unseen.

**Prerequisite work regardless of option (outside this decision, flagged for owners):** rotate the exposed WhatsApp token and move it to environment configuration; reconcile `backend/index.js` with the deployed copy; add `express-session` and a Node `engines` pin; review the unauthenticated PUT routes with the dev team; document the required environment variables.

**What would change this answer (revisit B when any of these is true):**
- Sustained traffic where the Vercel bill approaches the estimated cost of B at medium load (about USD 150-350/month, ESTIMATE; B's floor at small load is about USD 50-100/month, ESTIMATE).
- A requirement for long-running or asynchronous work (reliable order notifications via a queue and worker), or request limits that Vercel enforces.
- Compliance or data-classification requirements that need private networking, fixed egress or audit controls beyond the Vercel plan.
- Availability targets (RTO/RPO) that need controls not available on the current plan.
- A team with AWS and container skills and a platform owner, which would reduce B's operations score from 2.

## 8. Consequences
- **Benefits:** no migration risk or one-off effort, no new skills, lowest operations load.
- **Costs and risks:** the app stays coupled to Vercel's request model (lazy per-instance DB connects, no fixed egress IP). Observability remains weak (console logs only). The shared MongoDB dependency stays the main single point of failure. Usage-based cost has no ceiling without rate limits.
- **Follow-up work:** prerequisite fixes above; collect the missing context (section 2); re-run this analysis with a filled-in context form and real policy.

## 9. Assumptions
- ASSUMPTION: MongoDB and Redis are managed external services and do not move with the compute.
- ASSUMPTION: the team is small (1-3 developers) with no dedicated operations function.
- ASSUMPTION: the deployed `backend/index.js` is valid JavaScript and differs from the committed copy.
- ASSUMPTION: the live backend runs on Vercel (per `backend/vercel.json:3` and the frontend URLs), not on Render, although the OAuth callbacks name an `onrender.com` host.
- ASSUMPTION: vendor-specific statements in this ADR (for example that Vercel has no fixed egress IP and enforces request limits) come from general knowledge, not from the repo, and must be confirmed against current Vercel and AWS documentation.
- ASSUMPTION: the hard-coded WhatsApp token is live and exposed in git history.
- ASSUMPTION: provider capabilities (Vercel, Fargate, EC2) are general knowledge and must be checked against current vendor documentation.
- ASSUMPTION: all prices are ESTIMATES from model knowledge as of 2026-11-30, not quotes.

## 10. Open questions for the human reviewer
- [ ] What are the actual traffic, current Vercel plan and bill, and any limits or errors being hit?
- [ ] Where do MongoDB and Redis run (tier, region, backups, IP allowlist), and is the cache reachable from AWS?
- [ ] Which host actually serves production (Vercel or Render), which `index.js` is deployed, and which Google OAuth redirect URIs are registered?
- [ ] What are the required availability targets (RTO/RPO), data classification and compliance scope?
- [ ] Who owns operations, and what are the team's AWS and container skills?
- [ ] Has the WhatsApp token been rotated and purged from history?
- [ ] Do the organisation's real policies permit Vercel, Fargate and VM options? (policy files are placeholders)

## 11. Review record
- **Critic verdict:** round 1 = FAIL (6 MUST FIX, 12 SHOULD FIX). All 6 MUST FIX items and SHOULD FIX 1-7, 9-11 were applied in this version. Not yet re-reviewed by the critic. See `critic-review.md`.
- **Unresolved review issues:** SHOULD FIX 8 (partly: B and C cost score explained, but the lens outputs are not stored) and SHOULD FIX 12 (specialist outputs not stored in the Appendix, so key-reasons text could not be checked against them).
- **Human decision:** _to be filled in by the human reviewer._

## Appendix
Specialist outputs (repo fact sheet, policy, cost, resilience, security, operations, migration) are summarised in sections 4 to 6 above. In this test run the verbatim outputs were not stored in the repo. A real run should store them here.
