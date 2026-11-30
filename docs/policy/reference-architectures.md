# Reference architectures

> **PLACEHOLDER. NOT AUTHORITATIVE.** The patterns below are illustrative examples of the structure only. Replace this file with your organisation's real reference architectures (or links to them) and delete this banner.

## 1. Standard web service
- **Use when:** a customer-facing or internal HTTP service with a relational data store.
- **Pattern:** load balancer, stateless containers across at least two availability zones, managed relational database with a standby in a second zone, central logging and metrics.
- **Required controls:** guardrails 2.1, 2.2, 3.1, 5.1, 6.1.
- **Allowed variations:** <list>.

## 2. Event-driven processing
- **Use when:** asynchronous work, spiky load, decoupled services.
- **Pattern:** managed queue or topic, stateless workers, dead-letter handling, idempotent consumers.
- **Required controls:** <list>.

## 3. Batch / scheduled jobs
- **Use when:** periodic processing without a user waiting.
- **Pattern:** <describe>.

## 4. Deviation process
Describe how a team documents and gets approval for deviating from a reference architecture.
