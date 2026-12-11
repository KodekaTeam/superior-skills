# Row-Level Security

Use this guidance when database row-level security (RLS) is an existing or requested access boundary. Determine whether the actual database engine, version, provider, and project architecture support it. Do not introduce RLS merely because data has tenants; another established, verified isolation boundary may be appropriate. RLS does not replace authentication, function-level authorization, column-level controls, or least-privilege grants.

## Map the effective boundary

- Identify protected tables, operations, subjects, tenants, and explicitly authorized administrative or background access. Inventory API, worker, direct-client, reporting, view, function, and migration paths that can reach the data.
- Trace how authenticated identity and tenant membership reach the database. A client-supplied tenant ID or an unverified claim alone is not trusted identity. Ensure missing, invalid, or stale context cannot broaden access.
- Establish the actual database role and privileges used on each path, including connection poolers, role changes, impersonation, ownership, and privileged service credentials. Prevent session context from leaking between pooled requests; use a supported transaction-scoped mechanism or verify reliable reset on every checkout and failure path.
- Determine which paths can bypass or change policies, why they need that capability, and their separate authorization controls. A policy in a migration or an application query filter alone does not prove enforcement.

## Design policy for the real engine

- Express allowed rows and operations from the verified access contract. Check read, insert, update, and delete separately, including whether writes can change ownership or tenant membership. Consider related tables and alternate access paths without assuming a policy on one table protects another.
- Confirm that RLS is enabled where required, that applicable policies and ordinary privileges both exist, and that missing policy or context behaves safely according to the engine. Understand how multiple policies and role memberships combine before adding one.
- For PostgreSQL, verify both existing-row visibility and proposed-row checks (`USING` and `WITH CHECK` where applicable). Permissive and restrictive policies compose differently; check their combined effect. Superusers and roles with `BYPASSRLS` bypass policies, and table owners normally bypass them unless configured otherwise. `FORCE ROW LEVEL SECURITY` affects table owners, not superusers or `BYPASSRLS` roles. Verify the target version and provider's behavior in the [PostgreSQL RLS documentation](https://www.postgresql.org/docs/current/ddl-rowsecurity.html).
- Review views, functions, security-definer code, background jobs, and direct database access under their actual effective privileges. Do not assume their execution context matches an ordinary API request.
- Plan policy, grants, and application identity changes with the project's migration and deployment process. Account for existing data, mixed application versions, lockout, rollback or forward recovery, and privileged operational access. Do not change production policy or roles without authorization.

## Verify enforcement

Use an isolated database of the relevant engine and version with synthetic data and representative non-owner application roles. Exercise the real identity setup and request-to-database path when possible. Do not treat tests run only as an administrator, table owner, or bypass role as proof of ordinary user isolation.

- Confirm allowed reads and writes for an authorized subject and denied or filtered access to another subject's and tenant's rows, including guessed identifiers and list or aggregate queries.
- Test inserts with another tenant's ownership, updates that attempt to transfer ownership, and deletes of another tenant's rows. Check actual resulting data as well as the API response.
- Exercise absent or invalid identity, membership changes, role changes, and pooled connections reused across different users. Include legitimate privileged workflows and verify that unauthorized callers cannot obtain those privileges.
- Where applicable, test views, functions, jobs, direct access, and policy composition under their effective roles. Use engine-appropriate behavior for denied operations; an invisible row may result in zero affected rows rather than an error.

Report the engine and version, tested policies, roles and access paths, checks performed, bypass paths, rollout concerns, and unverified production configuration. If the actual database or effective role is unavailable, provide a verification plan and leave enforcement unverified.
