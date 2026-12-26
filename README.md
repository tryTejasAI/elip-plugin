# Elip plugins

Use [Elip](https://tryelip.ai) from your own AI assistant. There are two connectors. Pick the one that matches your Elip account.

- **Elip for Jobs**, for people looking for a job. Find jobs, tailor your resume and export it, and follow your applications.
  Address: `https://mcp.tryelip.ai/mcp`
- **Elip for Hiring**, for hiring teams. Talk to Elip in plain words: open a role, review candidates, ask for intros and manage your calls.
  Address: `https://hiring.mcp.tryelip.ai/mcp`

## Add it

**Claude Code**: the plugin adds the connector and slash commands for [jobs](./plugins/elip-jobs/README.md) or [hiring](./plugins/elip-hiring/README.md). For hiring, install `elip-hiring@elip` instead.

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-jobs@elip
```

**Claude (web and desktop)**: open [Connectors](https://claude.ai/customize/connectors), choose Add, then Add custom connector, and paste the address. On Team and Enterprise plans, an owner adds it first.

**ChatGPT (web)**: open [Plugins](https://chatgpt.com/plugins), select the plus button, then Add custom MCP server. Paste the address and choose OAuth. Your workspace may not allow this.

**Cursor and VS Code**: use the install buttons on [Elip for AI agents](https://tryelip.ai/agents).

## Sign in

Sign in on Elip's own page and approve the app. In Claude Code, run `/mcp` and pick the Elip connector to start.

## Moving from the old `elip` plugin

It was replaced by the two plugins above. Run `/plugin uninstall elip@elip`, then install the one you need.

## Help

[Elip for AI agents](https://tryelip.ai/agents) covers what the connectors do, how to disconnect and how to reach us. For a problem with this repo, [open an issue](https://github.com/tryTejasAI/elip-plugin/issues). Issues are public, so leave out personal details.

[Privacy](https://tryelip.ai/privacy) · [Terms](https://tryelip.ai/terms) · [MIT license](./LICENSE)
