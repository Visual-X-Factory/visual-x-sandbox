# Visual-X Sandbox

A workspace for developing and validating projects produced by
[Visual-X](https://github.com/Strategic-Minds-AI/visual-x). The repository
provides a Codex development team and a separate local directory for each
project; it does not yet import projects from Visual-X or deploy them.

## Get started

1. Install and authenticate the [Codex CLI](https://developers.openai.com/codex/cli/).
2. From the root of this repository, create a workspace for a project:

   ```sh
   mkdir -p projects/example
   ```

3. Place the project's source in that directory using its existing source
   control or export process. Use a distinct directory for each project.
4. Start `codex` **from the repository root**, trust the repository when
   prompted, and give it a task scoped to `projects/example`. For example:

   ```text
   Use the development team to assess projects/example, propose a plan, and
   implement the requested change with independent testing and review.
   ```

The project-scoped `.codex/config.toml` registers the team roles. Codex loads
project configuration only for trusted projects. See
[Codex multi-agent documentation](https://developers.openai.com/codex/multi-agent/)
for CLI and configuration details.

## Team

The main Codex session coordinates the work and delegates to these roles:

| Role | Responsibility |
| --- | --- |
| `product` | Clarify requirements and acceptance criteria |
| `architect` | Design the smallest compatible solution |
| `engineer` | Implement the agreed change |
| `qa` | Independently test behavior and report gaps |
| `security` | Review security and operational risks |
| `release` | Check release readiness and prepare a deployment plan |

`AGENTS.md` defines the handoffs and safety boundaries. Roles are instructions
for Codex subagents, not independent always-running services. The coordinator
decides which roles are needed for a task; no scheduler or automatic deployment
is included.

## Workspace and deployment boundaries

- `projects/` holds local project workspaces and is ignored by Git. Back up or
  commit project changes in each project's own repository; this sandbox will
  not preserve them.
- Separate directories organize projects but are **not security isolation**.
  Run untrusted projects in appropriately isolated environments with
  least-privilege credentials and network access.
- Use test or staging resources by default. A human must approve production
  deployments, destructive actions, and changes to secrets or permissions.
- Never commit credentials or copy production data into a workspace.

Visual-X's import/export format, deployment targets, and authentication
contracts have not been established here. An integration must define and
validate those contracts before projects can be synchronized or deployed
automatically.
