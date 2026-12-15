# Book Blueprint: Twelve Parts, 70 Chapters

The book has 70 chapters in twelve parts. The table gives each part's chapters and the challenges they address.

| Part | Subject | Chapters | Challenges |
| --- | --- | --- | --- |
| I | The Banking Agent Operations Platform | 1 | The running system every later chapter refers to |
| II | Architecture, authority and model governance | 2 to 9 | The agent refunded a scam payment nobody authorized; Model risk cannot validate an agent that changes every quarter; The demo agent beat the rules, should it replace them; One agent or many; A payment claim and a financial crime alert claimed the same customer; A business line wants its own platform; Agent memory disagrees with the core ledger; Which clock applies to this customer, this payment rail and this country |
| III | Data, context, retrieval and memory | 10 to 17 | The agent cited a policy retired last quarter; "Unauthorized" means different things for card and ACH; Retrieval ignored information barriers; The agent remembers what the customer asked us to erase; Sanctions list freshness; Two customers merged into one record, and one customer split in two; A long case history overflowed the context and the summary dropped the deadline; The agent misread the amount on a scanned statement |
| IV | Model behavior, prompts, routing and fallback | 18 to 23 | A prompt edit fixed one dispute and broke forty; The vendor updated the model overnight; Routing sent a hard case to the cheap model; The model refuses a legitimate suspicious-activity narrative; Schema-valid output carried the wrong value; The fallback model wrote a different customer notice |
| V | Orchestration, durable execution and core banking integration | 24 to 31 | Timeout after a payment posted: retry or not; A worker crashed mid-chargeback; New code broke in-flight cases; The core banking batch window; Two writers updated the same case at once; An approval arrived after the case had changed; Duplicate and out-of-order events created duplicate cases; A refund posted but the card network filing failed |
| VI | Evaluation, quality assurance and human oversight | 32 to 38 | We cannot tell whether the new agent is better; The judge model agrees with itself; Reviewers approve without reading; Confident and wrong on a regulated disclosure; The agent classified a scam as an authorised payment and withheld a refund the regime requires; The test set no longer matched production; The dashboard counted only the cases the agent finished |
| VII | Security, privacy, fraud and line-of-business isolation | 39 to 46 | A customer email carried an injected instruction; A service account with full permissions; Account numbers in traces; Data outside its permitted jurisdiction; The customer talked the agent into a full refund; A customer notice revealed that a suspicious activity report had been filed; One line of business's agent read another line's cases; Fraud rings probed the agent to learn its limits |
| VIII | Regulatory clocks, scaling and capacity | 47 to 53 | A fraud spike threatens the investigation deadline; The approval queue holds eight hundred credits; Token limits cap throughput; One line of business starved the rest; The sanctions screening queue backed up during a payments surge; The deadline clock ignored a public holiday; One peak day cost twice its budget |
| IX | Reliability, failure containment and recovery | 54 to 58 | A slow dependency took down everything; A region failed with cases in flight; Every model provider degraded at once; Backlog recovery overwhelmed the processor; The recovery drill passed on paper and failed in practice |
| X | Observability, audit and incident response | 59 to 63 | We cannot reconstruct what the agent did; Who declares an AI incident; The post-mortem blamed the model; Four regulators, one incident, four notification clocks; The audit trail could be altered |
| XI | Release engineering, third-party risk and ownership | 64 to 67 | Canary healthy, outcomes bad days later; Rolling back a prompt does not roll back behavior; Which of two hundred agents run which version; Vendor concentration and exit plans |
| XII | AI FinOps, unit economics and business value | 68 to 70 | The cost of one correctly resolved dispute; The cheaper model raised total cost; Is the agent fleet worth it |

The running scenario is **two workflows on one platform**: payment exceptions and scam claims (unauthorised payments, authorised push payment fraud, failed and misrouted payments) and financial crime alert investigation (transaction monitoring, sanctions screening and suspicious activity reporting). Card disputes in Chapters 1 and 2 are the first worked case of the payment workflow. Together they force every hard constraint at once: money movement, regulatory clocks that differ by country, adversaries, disclosure limits, and a full audit trail.

The global edition includes five challenges that extend the original outline, one in each of the parts below:

- **Part II:** Which clock applies to this customer, this payment rail and this country?
- **Part VI:** The agent classified a scam as an authorised payment and withheld a refund the regime requires.
- **Part VII:** A customer notice revealed that a suspicious activity report had been filed.
- **Part VIII:** The sanctions screening queue backed up during a payments surge.
- **Part X:** Four regulators, one incident, four notification clocks.

---

[Previous: Conventions](000d-conventions.md) | [Contents](README.md) | [Next: Regional regulatory atlas](000f-regional-regulatory-atlas.md)
