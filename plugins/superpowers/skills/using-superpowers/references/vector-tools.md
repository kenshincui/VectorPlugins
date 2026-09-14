# Vector host tools

Use the tools and schemas exposed by the current Vector session. Installing this
plugin does not enable additional tools or change workspace permissions.

- Read installed skills from the paths supplied by the session skill catalog.
  Do not assume a personal configuration directory or write host configuration.
- If `spawn_agent` is available and delegation is allowed, pass a bounded
  `task_name` and `message`. Use `fork_turns: "none"` for a self-contained brief.
  Model and reasoning settings inherit by default; use overrides only when
  authorized and supported by the current schema and available model list.
- Use `followup_task` to continue an existing implementer; `send_message` queues
  a message without starting an idle turn. Copy returned agent identifiers.
- Do useful independent work while children run. When idle, use `wait_agent`
  within its advertised timeout limit, and reconcile progress with `list_agents`.
- If delegation is unavailable, use `superpowers:executing-plans` sequentially.
  Do not claim that an independent reviewer ran when only self-review was possible.
- Use the session's planning, shell and file tools; names in upstream examples
  describe capabilities and must be mapped to the tools actually exposed.
- Inspect the current Git branch and worktree before branch operations. Follow
  repository instructions for commits, target branches and publication.
- The optional visual companion requires Node.js and Bash. When detached
  processes cannot survive, use `--foreground` with the host's managed process
  mechanism and retain the process handle. Do not change host policy to run it.

This package has no session-start hook, MCP server or automatic activation.
Invoke the desired Superpowers skill explicitly when it has not been loaded.
User instructions and workspace policy take precedence over the skill workflow.
