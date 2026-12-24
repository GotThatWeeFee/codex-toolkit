# Short Task Contract

Derive this brief from the request and inspected context. Maintain it internally; show it only when useful for a decision. Omit irrelevant fields and avoid asking the user to repeat known information.

- **Outcome:** The user-visible result, in one sentence.
- **Acceptance:** The observable conditions needed to establish the requested result; no fixed quota.
- **Business invariants:** Rules that would invalidate an otherwise plausible design.
- **Preservation map:** When extending an existing workflow, identify its entry point, downstream path, and contracts that must remain intact. Record any intended contract change and its justification before proposing an abstraction or recovery flow. Keep this proportional to the affected path; omit it when no existing behavior is involved.
- **Out of scope:** Specific adjacent work that must not enter this change.
- **Identity:** The identity relevant to the task. For code, establish checkout and dirty work; investigate package/assembly identity for dependency mismatches and actual prompt/settings identity for evaluations. Do not require every identity on every task.
- **Operating constraints:** Topology, persistence, permitted infrastructure, and deployment boundaries.
- **Continuation:** For sustained work, the next concrete checkpoint, its completion evidence, user-supplied budget and stop conditions, and the saved state needed to resume. Omit when irrelevant.
- **Authorized actions:** Inspection, editing, test execution, external actions, and Git actions within the recipient’s authorization.
- **Evidence needed:** Source, build, checks, user flow, or live evidence that establishes acceptance.
- **Decision needed:** Consequential unresolved decisions and the concrete answers needed to continue.

Inspect the existing implementation and contracts first. State the smallest coherent plan. Ask about unknowns that materially change the outcome, acceptance criteria, or design. Follow up until the affected decisions are concrete. Maintain scope. At completion, report the actual diff, rationale, evidence, and limits. Follow the current model-selection and authorization policy; do not add another kickoff gate.
