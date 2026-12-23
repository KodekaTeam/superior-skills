<p align="center">
  <img src="assets/profile.png" alt="Superior" width="240">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/KodekaTeam/superior-skills.svg" alt="License: MIT"></a>
  <a href="https://github.com/KodekaTeam/superior-skills/releases"><img src="https://img.shields.io/github/v/release/KodekaTeam/superior-skills?label=version&color=1f6feb" alt="Version"></a>
  <a href="https://skills.sh/kodekateam/superior-skills"><img src="https://skills.sh/b/kodekateam/superior-skills" alt="Skills.sh"></a>
</p>

<h1 align="center">Superior Skills</h1>

<p align="center">
`superior-skills` is a reusable instruction package for producing software changes that are contextual, evidence-based, and free from a generic template feel. It is not a collection of stylistic prohibitions. Its core principle is to make decisions from project evidence, preserve real functionality, and verify the resulting changes.
</p>

## Key differences

- Routing is divided by type of work rather than overlapping lists of anti-patterns.
- UI creation and UI auditing are separate, preventing implementation requests from turning into read-only audits.
- Extensive visual guidance uses progressive disclosure through `references/`.
- Each skill has a specific name and description to improve implicit invocation accuracy.
- One canonical `skills/` tree serves native plugin and standalone installations across supported coding agents.
- Shared baseline rules live in `AGENTS.md`; specialist details are loaded only when relevant.
- Agents are instructed to record verified material implementation work in an indexed `docs/implementation-timeline/` by default, with accepted intent and maintenance knowledge curated into existing guides or decisions when useful, unless the user opts out.

## Structure

```text
superior-skills/
|-- VERSION
|-- CODE_OF_CONDUCT.md
|-- CONTRIBUTING.md
|-- SECURITY.md
|-- LICENSE
|-- AGENTS.md
|-- CLAUDE.md
|-- INSTALL.md
|-- plugin.json                # Portable Agent Plugin and Antigravity marker
|-- gemini-extension.json      # Gemini CLI extension
|-- kimi.plugin.json           # Kimi Code plugin
|-- skills/                    # Canonical portable skills
|-- scripts/                   # Package validation
|-- .codex-plugin/             # Codex compatibility manifest
|-- .cursor-plugin/            # Cursor manifest and repository marketplace
|-- .claude-plugin/            # Claude Code manifest and marketplace
|-- principles/
|   |-- README.md
|   `-- documentation-continuity.md
`-- .agents/
    `-- plugins/               # Codex repository marketplace
```

## Community and governance

- [Contributing guide](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
- [MIT License](LICENSE)

## Install

Superior can be installed as standalone Agent Skills through the Skills CLI or as a portable plugin through a supported host. Start a new agent session after installation.

### Skills CLI

Install from [skills.sh](https://skills.sh/kodekateam/superior-skills) with `npx`:

```shell
npx skills add KodekaTeam/superior-skills
```

The interactive installer lets you choose the skills, target agents, and project or global scope. Use the host-specific options below when you want the packaged plugin instead.

### Codex

```shell
codex plugin marketplace add KodekaTeam/superior-skills
codex plugin add superior-skills@superior-skills
```

You can also add the repository from the Codex plugin marketplace UI and select **Superior Skills**.

### Cursor

Open **Cursor Settings → Plugins**, paste the repository URL below into the plugin search box, then install **Superior Skills**:

```text
https://github.com/KodekaTeam/superior-skills
```

### Claude Code

Run these commands inside Claude Code:

```text
/plugin marketplace add KodekaTeam/superior-skills
/plugin install superior-skills@superior-skills
```

### Gemini CLI

Install the repository as a native Gemini extension, then start a new session:

```shell
gemini extensions install https://github.com/KodekaTeam/superior-skills
```

### Google Antigravity

Antigravity CLI can install the repository as a skill bundle:

```shell
agy plugin install https://github.com/KodekaTeam/superior-skills
```

For Antigravity IDE, copy the complete package into `.agents/plugins/superior-skills/` for workspace scope or `~/.gemini/config/plugins/superior-skills/` for global scope.

### Kimi Code

Install the repository from the Kimi Code plugin manager, then run `/reload` or start a new session:

```text
/plugins install https://github.com/KodekaTeam/superior-skills
```

### Cline, Muse Code, and Hermes Agent

- **Cline:** use Skills CLI and select Cline, or copy the selected skill folders into `.cline/skills/` or `~/.cline/skills/`.
- **Muse Code:** copy skills into `.agents/skills/`, or import an existing Codex installation with `muse skills import --from codex`.
- **Hermes Agent:** find and install individual Superior skills through its `skills-sh` source with `hermes skills search superior --source skills-sh`.

### Standalone Agent Skills

For agents without plugin support, copy the folders inside `skills/` into the agent's project-level or user-level skills directory. For Codex-compatible project layouts, that directory is commonly `.agents/skills/`.

If the target already has an `AGENTS.md` or `CLAUDE.md`, merge the relevant sections instead of replacing project-specific commands and rules.

See [`INSTALL.md`](INSTALL.md) for local development, update, removal, and troubleshooting instructions. Step-by-step guides are also available in [`tutorial/english/`](tutorial/english/README.md).

## Update

Use the update method that matches the installation. Plugin installations keep their own cached copy, so refresh the marketplace and start a new session afterward.

### Skills CLI

```shell
npx skills update
```

### Codex

```shell
codex plugin marketplace upgrade superior-skills
```

### Claude Code

```shell
claude plugin marketplace update superior-skills
claude plugin update superior-skills@superior-skills
```

### Gemini CLI

```shell
gemini extensions update superior-skills
```

Restart Gemini CLI after the extension update.

### Google Antigravity

Update the installed plugin through Antigravity's plugin manager. For manually copied IDE packages, replace the existing `superior-skills` plugin directory with the latest repository contents.

### Kimi Code

Open `/plugins`, select **Superior Skills**, and use the available update action. Run `/reload` afterward.

### Cursor

Open **Cursor Settings → Plugins**, locate **Superior Skills**, and select the available update or reinstall action. Run **Developer: Reload Window** afterward.

Standalone copies do not update automatically; replace the installed `superior-*` skill folders with the latest folders from this repository.

## Usage

Skills are selected automatically from the task context or can be invoked explicitly, for example with `$superior-ux`, `$superior-code-review`, `$superior-delivery`, or `$superior-docs`. The portable entrypoint is [`plugin.json`](plugin.json), and canonical skill definitions live under [`skills/`](skills/).

Use `$superior-docs` to draft a PRD or technical specification. Choose `$superior-security` for application threat modeling and `$superior-api-security` for REST endpoint hardening.

## FAQ

### Does Superior install an MCP server or require credentials?

No. Superior is currently a skills-only plugin. It does not install an MCP server, lifecycle hook, credential, or external service.

### Where are the skills installed?

Plugin hosts normally install a cached plugin package and read its root `skills/` directory. Standalone hosts instead discover copied skills from their own project or user directories, such as `.agents/skills/`, `.cline/skills/`, or `~/.hermes/skills/`.

### Why is an updated skill not active yet?

Refresh or update the marketplace and start a new conversation or agent session. Existing sessions may retain the skill version loaded when the session began.

### Does Superior write implementation documentation automatically?

For material, verified implementation work, `superior-docs` instructs the agent to record a focused entry under `docs/implementation-timeline/<feature>/` in the target project. It may also update a living implementation guide or decision when the current feature contract, criteria, invariants, or safe maintenance path changed. The instructions exclude raw prompts, chat transcripts, and hidden reasoning. An explicit request not to create documentation always takes precedence. Recording depends on the agent loading and following the instructions; Superior does not enforce it with a hook.

### Can I install only one skill?

The plugin installs the complete package so routing and shared references remain consistent. For a standalone setup, individual `superior-*` folders can be copied, but any referenced files must be copied with them.

### What happened to `superior-copy`?

The copywriting skill is now named `superior-copywriting`. Update explicit `$superior-copy` references to `$superior-copywriting`. If you installed standalone skill folders manually, remove the old `superior-copy` folder and install the new one to avoid duplicate discovery.

## Output principles

Superior prioritizes:

- local evidence over generic preferences;
- hierarchy and task flow before decoration;
- honest data and claims;
- controls and states that actually work;
- accessibility and responsive behavior as part of quality;
- small solutions that preserve correctness;
- verification proportionate to the risk of the change.

The briefs and rationale used to develop the documentation workflow live in `principles/`. That directory is intended for package maintainers; portable runtime instructions live in `skills/superior-docs/`.

Explicit user instructions and more specific project rules always take precedence over this package's general preferences.
