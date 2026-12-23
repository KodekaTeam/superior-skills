# Turn risk into acceptance criteria

Express a security requirement as an observable property of a business operation. Capture the actor, resource, relevant state, allowed result, forbidden effect and responsible boundary. Separate accepted constraints from recommendations and assumptions.

Example for a private receipt: the authorized account may retrieve a processed receipt. Another account must receive neither its content nor a reusable access URL. Check both the response and the storage access decision with synthetic accounts. Record only sanitized evidence.

For availability, retention and privileged approvals, obtain thresholds or policy from the project owner or authoritative sources. Identify unresolved decisions and their impact. Keep a proposed control distinct from the evidence that would verify it. Revisit criteria when the integration or actor changes.
