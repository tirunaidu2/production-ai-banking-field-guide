<img width="2048" height="2048" alt="hf_20261215_223514_f79a78f1-7c9d-40e5-a8e2-65f8b91bd50a" src="https://github.com/user-attachments/assets/3555e44a-e159-4888-aec4-39305eeef2ed" />

# Production AI in Banking

*Taking AI from Pilot to Production in a Regulated Bank*, by Tiru Naidu.

One Markdown file per chapter. Diagrams are Mermaid, which GitHub renders in place.

**Read the book:** start at [book/](book/README.md), which has a linked table of contents. The [annotated table of contents](book/000c-annotated-table-of-contents.md) maps every challenge to its symptom, accountable executive and directive.

**Sources:** [SOURCES.md](SOURCES.md) lists every source with the date it was checked. It lives here so it can be updated after publication.

## What the book covers

A bank's AI agents rarely fail the way their demo suggested. Decisions carry regulatory clocks, money movement needs maker-checker control, every output must be explainable to an examiner months later, and model changes land inside model risk governance. The book takes a fictional retail bank, runs two workflows on one platform (payment exceptions and scam claims, and financial crime alert investigation), and works through 69 production challenges across the United States, United Kingdom, European Union, Australia, Asia and Africa.

[Chapter 1](book/001-banking-agent-operations-platform.md) defines the **Banking Agent Operations Platform (BAOP)**: control-plane components C1 to C8, execution-plane components E1 to E10, external systems S1 to S9, contracts K1 to K8 and workload assumptions. Chapters 2 to 70 each answer four questions:

1. What exactly is the challenge?
2. What evidence establishes the cause?
3. What should I direct my teams to do?
4. How will we verify the fix works?

Every challenge chapter uses the same seven sections: *Decision brief, Diagnosis, Prescriptive solution, Engineering execution, Verification, Regulatory lens* and *Leadership directive*.

| Part | Subject | Chapters |
| :--- | :--- | :--- |
| I | The Banking Agent Operations Platform | [1](book/001-banking-agent-operations-platform.md) |
| II | Architecture, Authority and Model Governance | [2](book/002-agent-refunded-scam-payment-nobody-authorized.md) to 9 |
| III | Data, Context, Retrieval and Memory | [10](book/010-policy-retired-last-quarter.md) to 17 |
| IV | Model Behavior, Prompts, Routing and Fallback | [18](book/018-prompt-edit-fixed-one-broke-forty.md) to 23 |
| V | Orchestration, Durable Execution and Core Banking Integration | [24](book/024-timeout-after-payment-posted.md) to 31 |
| VI | Evaluation, Quality Assurance and Human Oversight | [32](book/032-cannot-tell-whether-agent-is-better.md) to 38 |
| VII | Security, Privacy, Fraud and Line-of-Business Isolation | [39](book/039-email-carried-injected-instruction.md) to 46 |
| VIII | Regulatory Clocks, Scaling and Capacity | [47](book/047-fraud-spike-threatens-deadline.md) to 53 |
| IX | Reliability, Failure Containment and Recovery | [54](book/054-slow-dependency-took-down-everything.md) to 58 |
| X | Observability, Audit and Incident Response | [59](book/059-cannot-reconstruct-what-agent-did.md) to 63 |
| XI | Release Engineering, Third-Party Risk and Ownership | [64](book/064-canary-healthy-outcomes-days-later.md) to 67 |
| XII | AI FinOps, Unit Economics and Business Value | [68](book/068-cost-of-one-resolved-dispute.md) to 70 |

## Evidence labels

Every incident narrative is marked **Illustrative incident**: it is constructed for teaching and describes no specific bank, customer or event. Every number carries one of these labels:

| Label | Meaning |
| :--- | :--- |
| Worked example | Arithmetic from stated assumptions. Redo it with your own figures. |
| Simulated | Output of a model or simulation you can rebuild and rerun. |
| Cited | A figure or rule taken from a source listed in [SOURCES.md](SOURCES.md). |

Regulatory sections are orientation, not legal advice. Each rule carries the date it was checked, and rules that rest on a secondary summary are marked.

## Layout

| Path | What it contains |
| :--- | :--- |
| `book/README.md` | Linked table of contents by part. |
| `book/000a-*.md` to `book/000f-*.md` | Front matter: title and copyright, preface, annotated table of contents, conventions, blueprint, regional regulatory atlas. |
| `book/001-*.md` to `book/070-*.md` | The 70 chapters, named `NNN-slug.md`. |
| `book/071-appendix-a-platform-reference.md` | Appendix A: platform reference. |
| `book/072-appendix-b-source-list.md` | Appendix B: pointer to `SOURCES.md`. |
| `book/073-acronyms-and-abbreviations.md` | Acronyms and abbreviations. |
| `SOURCES.md` | Every source, with the date it was checked. |

## How this book was made
**Input and direction: Tir Naidu.** Tiru chose the subject, set the scope and audience, and supplied the banking context and leadership judgment the book is built on. He reviewed the drafts and is responsible for the published text.
**Prepared by: Claude.** Claude, an AI model made by Anthropic, researched the sources and drafted the chapters, tables and code, then revised them to Tiru's direction.

## Disclaimer

Everything here (text, code, policy examples, tables and figures) is provided "as is", without warranty of any kind. Workload figures, capacities, costs and rates are illustrative assumptions, not benchmarks or prices. The author accepts no liability for any loss arising from use of or reliance on it. Review and test anything before you use it in systems you own or are authorized to change. See the [copyright and notices](book/000a-title-and-copyright.md#copyright-and-notices) page.

## Copyright

Copyright © 2026 Tiru Naidu. All rights reserved.

You may read this book for your own learning. No part of it may be republished, redistributed or adapted without the author's written permission.
