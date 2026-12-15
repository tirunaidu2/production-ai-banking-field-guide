# Preface: The Demo Passes. The Audit Does Not.

A bank's AI agent almost never fails the way its demo suggested it might. The model answers fluently, the dashboards are green, and the trouble surfaces somewhere else: a scam refund that no one with authority approved, a dispute that blew through its regulatory clock while the queue looked healthy, a model that nobody can validate because it changed after the last review.

Banking changes the shape of every production AI problem. Decisions carry **regulatory clocks** measured in business days. Money movement needs **maker-checker** separation, not just a confidence score. Every output must be explainable to an examiner months later. Model changes land inside **model risk governance**, which assumes models stay still between validations. An agent breaks all four assumptions at once.

This book is written for the person who must decide what happens next, and who is rarely the engineer closest to the code. That is the CTO, the Chief Data and AI Officer, the Chief Risk Officer's delegate, or the principal architect. Open it during an incident, an architecture review or a release gate. Find the chapter whose title matches what you are seeing. Each chapter answers four questions:

1. **What exactly is the challenge?** The symptom, the expected and observed behavior, and the regulatory and financial exposure.
2. **What evidence establishes the cause?** The competing explanations, and the trace, ledger or system-of-record evidence that separates them.
3. **What should I direct my teams to do?** Containment, a durable fix, its trade-offs, and the decision that belongs to leadership and not to engineering.
4. **How will we verify the fix works?** A reproducible test, acceptance criteria, sign-off evidence, and what to monitor after release, checked in the system where the bank records the outcome.

## Who this book is for

- **CTOs, Chief Data and AI Officers and heads of platform** accountable for agents that take consequential actions on customer accounts.
- **Enterprise and principal architects** who define platform contracts, control points and the boundaries of agent autonomy.
- **Risk, compliance and internal audit leaders** who must test whether the controls around an agent actually operate, not just exist on paper.
- **Operations and product owners** who run shared AI capabilities across business lines, regions and legal entities.

You should be comfortable reading architecture diagrams, short code listings and policy tables. You do not need a machine learning background. The book does not survey models, rank vendors or promise benchmark numbers.

---

[Previous: Title and copyright](000a-title-and-copyright.md) | [Contents](README.md) | [Next: Annotated table of contents](000c-annotated-table-of-contents.md)
