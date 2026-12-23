# Product requirements

Start from a decision the reader needs to make. Reuse the issue, brief or existing PRD and identify its status and source. A first draft may contain unresolved questions. Ask when the answer changes audience, consent, data ownership, cost or what counts as success. Continue with independent sections.

- Describe the current problem, who encounters it, the desired outcome and explicit exclusions. Keep proposed success measures separate from measured baselines and approved targets.
- Walk the main journey from entry to observable completion. Identify roles, allowed actions, exceptions and what users must be able to recover. Use `superior-ux` for consequential journey choices.
- Write observable acceptance examples for the important rules, including a refusal or interrupted path when material. State dependencies, accessibility and operational constraints only where relevant.
- Identify sensitive data, privileged actions and business harm. Use `superior-security` for cross-component risks and include the required outcome and evidence. Leave technology choices to the design unless already constrained.

Example draft for branch reporting: a manager assigned to one branch can export that branch's totals. An unauthorized branch must contribute no rows or totals. Whether historical exports survive reassignment is an open product decision. Do not infer approval or a retention period from an existing export button.

Close with decisions needed, their consequences and available evidence. Skip empty sections, invented personas and metric targets.
