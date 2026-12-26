# Elip plugins

Use [Elip](https://tryelip.ai) from your own AI assistant. There are two connectors. Pick the one that matches your Elip account.

- **Elip for Jobs**, for job seekers. Find jobs that fit you, tailor your resume and export it as a PDF, and track your applications.
- **Elip for Hiring**, for hiring teams. Talk to Elip, your AI recruiter, in plain words: open a role, review candidates, ask for intros and manage your calls. Elip shows you a job post or an intro in full before it goes out.

| Connector | Address |
| :--- | :--- |
| Elip for Jobs | `https://mcp.tryelip.ai/mcp` |
| Elip for Hiring | `https://hiring.mcp.tryelip.ai/mcp` |

## Add it

The commands below add Elip for Jobs. For hiring, use `elip-hiring` and the Hiring address instead.

**Claude Code**

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-jobs@elip
```

The plugin includes the connector and slash commands for [jobs](./plugins/elip-jobs/README.md) or [hiring](./plugins/elip-hiring/README.md).

**Claude (web and desktop)**: open [Connectors](https://claude.ai/customize/connectors), choose Add, then Add custom connector, and paste the address. On Team and Enterprise plans, an owner adds it first.

**ChatGPT (web)**: open [Plugins](https://chatgpt.com/plugins), select the plus button, then Add custom MCP server. Paste the address and choose OAuth. Your plan or workspace may not allow this.

**Cursor**: add this to `~/.cursor/mcp.json`:

```json
{"mcpServers": {"elip-jobs": {"url": "https://mcp.tryelip.ai/mcp"}}}
```

**VS Code**: run this in a terminal:

```bash
code --add-mcp '{"name":"elip-jobs","type":"http","url":"https://mcp.tryelip.ai/mcp"}'
```

## Sign in

Your app opens Elip's sign-in page in the browser. Sign in with your Elip account and allow access. In Claude Code, run `/mcp` and pick the Elip connector to start. If you pick the wrong connector for your account, sign-in tells you which one to use.

## Moving from the old `elip` plugin

It was replaced by the two plugins above. Run `/plugin uninstall elip@elip`, then install the one you need.

## Help

[Open an issue](https://github.com/tryTejasAI/elip-plugin/issues). Issues are public, so leave out personal details.

[Privacy](https://tryelip.ai/privacy) · [Terms](https://tryelip.ai/terms) · [MIT license](./LICENSE)
