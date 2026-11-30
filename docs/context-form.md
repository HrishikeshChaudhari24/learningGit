# Context form

The repo cannot tell the agent everything. Fill in what you know before you ask the orchestrator a question, or paste it into the chat. Anything left blank becomes an **assumption** in the ADR and lowers its confidence.

## Decision
- **Question:** (e.g. "Should we use RDS for the orders database?")
- **Options you already have in mind:**
- **Deadline or trigger for the decision:**

## Current setup (the repo often cannot show this)
- **Where each component runs today** (for example PostgreSQL, PgBouncer, Redis: managed service, VM, container, which account or region):
- **Versions and sizes** (instance types, storage, replicas, engine versions):
- **Current monthly cost** of these components (approximate is fine):
- **Backups today** (what, how often, ever restored in a test?):
- **Who looks after it today:**

## Workload
- **Expected load** (requests/sec, peak vs average, growth in 12 months):
- **Data size now / in 12 months:**
- **Read/write ratio and access pattern:**
- **Criticality** (internal tool, customer-facing, revenue-critical, regulated):

## Availability and recovery
- **Availability target** (e.g. 99.9%):
- **RTO** (max tolerable downtime):
- **RPO** (max tolerable data loss):
- **Planned downtime windows allowed?**

## Security and compliance
- **Data classification:**
- **Regulatory or internal requirements** (residency, audit, encryption, retention):
- **Network constraints** (private only, approved connectivity):

## Cost
- **Budget range or ceiling (monthly):**
- **Cost model preference** (reserved/committed vs pay-as-you-go):

## Team
- **Team size:**
- **Relevant skills and tools already in use:**
- **On-call model** (24x7, business hours, platform team):
- **Platform or central teams that can help:**

## Constraints
- **Technologies already mandated or banned:**
- **Existing contracts or commitments:**
- **Timeline for migration:**
- **Anything else the agent should know:**
