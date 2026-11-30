# Cloud guardrails

> **PLACEHOLDER. NOT AUTHORITATIVE.** The clauses below are illustrative examples of the structure only. Replace this file with your organisation's real guardrails and delete this banner.

## 1. Identity and access
- 1.1 Services use role-based identities. Long-lived static credentials are not permitted.
- 1.2 Access follows least privilege and is reviewed periodically.

## 2. Encryption
- 2.1 Data at rest is encrypted for all stores that hold non-public data.
- 2.2 Data in transit uses TLS. State the minimum version.
- 2.3 Keys are managed by the approved key management service.

## 3. Network
- 3.1 Data stores are not directly reachable from the public internet.
- 3.2 Ingress passes through approved gateways or load balancers.

## 4. Regions and residency
- 4.1 Approved regions: <list>.
- 4.2 Data classified as <class> must not leave <region/jurisdiction>.

## 5. Logging and audit
- 5.1 Access and administrative actions are logged to the central logging service.
- 5.2 Logs are retained for <period>.

## 6. Backup and recovery
- 6.1 Production data stores have automated backups and a documented restore test at least <frequency>.
- 6.2 Tier-1 systems must define RTO and RPO.

## 7. Patching and lifecycle
- 7.1 Engines and runtimes must be on a vendor-supported version.
