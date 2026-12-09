# meshpoint-dev/setup

Give a cloud agent or CI job the team's memory. The action installs the [Meshpoint](https://meshpoint.dev) CLI, logs in with a service account token and writes the branch's context into `AGENTS.md` in the checkout, where Copilot coding agent, Codex, Claude Code and most other agents read it.

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: 22
  - uses: meshpoint-dev/setup@v1
    with:
      token: ${{ secrets.MESHPOINT_TOKEN }}
```

`MESHPOINT_TOKEN` is a service account token: Org page, Service accounts, New account (admins and owners). It belongs to the organization, not to a person, lives a year and is revoked from the same card. See [Cloud agents and CI](https://docs.meshpoint.dev/cloud-agents/).

## Inputs

| Input | Default | What |
|---|---|---|
| `token` | required | The service account token. |
| `base-url` | `https://api.meshpoint.dev` | The API the CLI talks to. |
| `context` | `true` | Write the session-start context (team knowledge with item ids, verification marks, teammates active) into `AGENTS.md` between `<!-- meshpoint:context start -->` and `<!-- meshpoint:context end -->`. Not meant to be committed. |
| `mcp` | `false` | Also register the Meshpoint MCP server in the workspace's `.mcp.json`, for agents that take tools (recall, file context, item writes). |
| `check` | `false` | Run the team's convention checks over the checkout with `meshpoint check`; a finding fails the job. On pull requests only files changed against the base branch are scanned, with the base branch's checks. |
| `version` | `1` | The `@meshpoint/cli` version range to install. |

A failure in the context or MCP step prints a warning and the job continues; a `check` finding fails the job, which is its point. Node 20 or newer must be on the runner (`actions/setup-node` or the default image).

## Copilot coding agent

Put the step in `.github/workflows/copilot-setup-steps.yml`; the agent then starts with the team's memory in its instructions. Items the agent records with `meshpoint items put` carry the service account as provenance.

## Codex cloud, Claude Code on the web

Those environments run a setup script rather than a workflow. Use the three commands the action wraps:

```sh
npm i -g @meshpoint/cli
meshpoint login --base-url https://api.meshpoint.dev --token "$MESHPOINT_TOKEN"
meshpoint context write
```

## License

MIT
