# Technical specifications

Anchor the design to an accepted criterion or clearly labeled proposal. Separate current behavior, proposed changes and unresolved choices. Stop at design for a specification-only request.

1. Trace the active entry point through its owners, data stores and integrations. Explain which existing capability can be reused and which boundary must change.
2. Describe the smallest change that satisfies the rule. For a consequential choice, compare the viable alternative against the same constraints and record the tradeoff. Keep unapproved choices out of accepted decisions.
3. Specify changed contracts where they matter: inputs, outputs, authorization, persistence, consistency, failure and retry behavior. Point to authoritative schemas instead of copying them. Use the relevant architecture, logic, API security or database skill for decisions in that domain.
4. Pair risky transitions with observable checks, compatibility needs, rollout order and safe recovery. Mark checks as proposed until run.

For a queued branch export, distinguish access at request, processing and download. Specify who owns the authorization decision at each point and what happens if membership changes. Leave unresolved policy visible. A successful enqueue proves only acceptance of the job.

Update current-state guides when the change is verified. Preserve the original decision context if delivery differs from the design.
