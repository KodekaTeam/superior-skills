# Model the changed flow

Start with a concrete business action and its intended recipient. Sketch the shortest relevant data flow, including background processing and third parties. Mark where identity, authority, ownership, format or storage changes. Identify the deployment assumptions that make an existing control effective.

For each important transition ask what could leave the wrong actor in control, disclose data, corrupt state or prevent recovery. Prioritize plausible harm by exposure, sensitivity, affected population and reversibility. Avoid unsupported probability scores.

Example: an export moves from a user's session to a privileged worker and private storage. The worker's access does not establish the recipient's entitlement. Identify which service scopes the job, how membership changes affect delivery and how an isolated test can confirm the decision. If access policy is undecided, record the question.

Review the model after changes to roles, data, integrations or deployment. Retire risks only with evidence or an explicit risk decision by the responsible party.

Method reference: [OWASP Threat Modeling](https://owasp.org/www-community/Threat_Modeling).
