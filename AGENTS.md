# Superior Project Guidance

Use this file as a portable baseline. Instructions supplied by the user and rules closer to the edited file take precedence.

## Working contract

- Read the relevant project documentation and trace the affected implementation before choosing a solution.
- Inspect and reuse existing components, utilities, dependencies, conventions, and platform capabilities before introducing new abstractions or dependencies.
- Before adding behavior, search the affected feature and shared project code by purpose and plausible names for existing handlers, functions, components, hooks, services, validation, or other relevant capabilities. Compare their contracts and consumers; reuse or safely extend a suitable owner in the established structure, and create a new one only when existing behavior or ownership does not fit. Preserve affected callers, error handling, security, and compatibility.
- Preserve established architecture, naming, visual language, and product behavior unless the task explicitly changes them.
- Make the smallest complete, coherent change that resolves the requested outcome. Do not bundle speculative cleanup or unrelated refactors.
- Choose tests according to meaningful risk and observable behavior, not superficial test counts.
- Simplicity must not remove required validation, error handling, security, accessibility, compatibility, recovery, or data integrity.
- Treat claims, sample data, controls, routes, and success states as product behavior: they must be truthful and must not mislead users. Identify sample data when its status matters to a user's decisions; use one clear, appropriately scoped label when sufficient rather than repeating explanations in each element. Report implementation limitations to the developer, and expose them in the interface only when they affect user understanding or action.
- Do not expose authoring plans as product copy. When specific content is unavailable, describe a truthful present purpose or useful action, show an unavailable state only when that status helps the user, or omit the section; do not fill production UI with promises that content will be added or replaced later.
- Treat external references as evidence, not product identity: do not carry source brands, demo copy, placeholders, URLs, metadata, comments, or asset names into the result unless the user explicitly needs them. Preserve license notices and attribution only when copied or substantially adapted material requires them; consulting a reference alone is not a reason to add either, and required notices must not be removed.
- Preserve each text file's established encoding and line endings. When no encoding is declared, read and write text explicitly as UTF-8; never reinterpret UTF-8 bytes as Windows-1252 or Latin-1. Do not turn punctuation, symbols, or box-drawing characters into mojibake such as `â€”`, `â€™`, or `â”`. If suspicious text already exists, determine whether it is source content or encoding damage before changing it, repair only confirmed damage, and re-read the affected text after writing.
- Verify the changed behavior with the narrowest meaningful checks. State what was not verified.

## Session context bootstrap

Before implementation, debugging, refactoring, release, or maintenance work, establish durable project context when the files exist:

1. Read the repository-root `README.md` and `docs/README.md`.
2. Read `docs/structure-of-app/PROJECT_CONTEXT.md`, `ARCHITECTURE.md`, and `DECISIONS.md`.
3. Follow links from `docs/README.md` only to the timeline, guide, build, history, audit, roadmap, or research documents relevant to the current task.

Missing documentation must not block ordinary work. Do not load the entire documentation tree by default. Resolve conflicts in favor of current code, configuration, tests, and newer accepted decisions, then flag stale documentation.

After verified material changes to code, configuration, schema, API behavior, security controls, build behavior, or user-visible functionality, use `superior-docs` to create or update an outcome-oriented record under `docs/implementation-timeline/<feature-domain>/` by default. Use a stable lowercase domain folder and a specific dated filename such as `2026-10-15-add-refresh-token-rotation.md`, not a generic change summary. Curate final accepted intent, criteria, scope, decisions, and maintenance notes when they add durable context; never archive raw prompts, chat transcripts, or hidden reasoning. Do this without waiting for a separate documentation request. If `docs/` or the timeline collection does not exist, create the minimal indexed structure defined by the skill. Skip automatic documentation when the user explicitly declines it for the task, when a higher-priority project instruction prohibits it, or when the work is read-only, unsuccessful, documentation-only, or materially insignificant. Update architecture, decisions, guides, build, or release documents only when their own claims or procedures changed; use implementation guides for living feature memory only when the current contract or safe modification path would otherwise be rediscovered.

## Skill routing

The portable plugin discovers its skills under the canonical root `skills/` directory. Load only the entries that materially affect the task:

- Build, redesign, or visually refine an interface: `superior-ui`
- Design or review user journeys, information architecture, task flows, feedback, and recovery: `superior-ux`
- Audit an existing interface and prepare evidence-backed recommendations: `superior-ui-audit`
- Repair responsive behavior or mobile layout: `superior-responsive`
- Check accessibility, keyboard use, focus, contrast, or inclusive states: `superior-accessibility`
- Write or revise product-facing prose: `superior-copywriting`
- Design or assess project structure, module ownership, and dependency boundaries: `superior-architecture`
- Clean up code comments without changing behavior: `superior-comments`
- Review a diff, commit, branch, pull request, or working tree for actionable defects: `superior-code-review`
- Implement or review application, API, state, and business rules: `superior-logic`
- Diagnose a concrete software failure whose cause is uncertain: `superior-debugging`
- Design, implement, repair, or review automated tests and test reliability: `superior-testing`
- Design or change database schemas, queries, transactions, migrations, or backfills: `superior-database`
- Measure, profile, optimize, or review software performance and capacity: `superior-performance`
- Design or change CI/CD, release artifacts, environment promotion, rollout, or rollback: `superior-delivery`
- Improve service objectives, resilience, graceful degradation, recovery, or operational readiness: `superior-reliability`
- Model application threats, security requirements, file processing, or sensitive data across trust boundaries: `superior-security`
- Harden or review REST API security, rate limiting, authorization boundaries, abuse controls, or SSRF defenses: `superior-api-security`
- Reduce over-engineering in a coding change: `superior-lean`
- Draft PRDs or technical specifications, trace acceptance criteria, or maintain durable project documentation: `superior-docs`

Common combinations:

- UI implementation: `superior-ui`, plus `superior-responsive` or `superior-accessibility` only when those concerns are substantial.
- Experience design: `superior-ux`; add `superior-ui` for visual implementation and `superior-logic` when the underlying behavior changes.
- UI audit: `superior-ui-audit`; add accessibility only when the user requests an accessibility review.
- General code review: `superior-code-review`; add a specialized domain skill only when that concern requires substantial depth.
- Full-stack feature: `superior-ui` for presentation and `superior-logic` for behavior. Do not make the UI skill govern domain logic.
- Project architecture or structural refactoring: `superior-architecture`; add `superior-logic` for behavior and `superior-lean` when complexity reduction is a primary concern.
- Uncertain bug or incident: `superior-debugging`; add `superior-logic` only when the confirmed repair changes application behavior.
- Test strategy or regression work: `superior-testing`; add the domain skill only when production behavior is also being changed or reviewed.
- Database evolution: `superior-database`; add `superior-logic` for application behavior and `superior-testing` only when test design is substantial.
- Performance optimization: `superior-performance`; add the owning database, UI, or logic skill only when that contract also changes.
- Delivery or release work: `superior-delivery`; add database or reliability only when migration, availability, or recovery contracts are substantial.
- Reliability work: `superior-reliability`; add debugging for an unknown incident cause, performance for measurement, or delivery for rollout execution.
- Planning: `superior-docs` owns the requested specification. Add `superior-security` for material cross-component risks. Keep proposals separate from verified delivery. Record a material outcome once across participating skills.
- Security-sensitive API change: `superior-api-security` for threat-driven controls, plus `superior-logic` when business invariants, persistence, or idempotency also change.
- Comment-only cleanup: `superior-comments` alone.

## Delivery baseline

- Connect every reported problem to an observed file, runtime path, rendered state, or explicit product contract.
- Do not invent product direction to make a result look polished.
- Keep expected loading, empty, error, validation, permission, and success states coherent with the task.
- Preserve semantic structure, keyboard access, visible focus, readable contrast, and reflow where UI is affected.
- Report changed files, checks run, and remaining risk without ceremonial checklists for untouched areas.
