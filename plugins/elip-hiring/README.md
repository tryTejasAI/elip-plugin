# Elip for Hiring

Work with [Elip](https://tryelip.ai), your AI recruiter, in the chat you already use. This plugin connects your company's Elip account to your AI assistant.

## What it can do

- **Set up a role** with Elip from a line, a link or a whole job description, and change it later
- **Show your open roles** and what needs you
- **Review people** Elip ranks and those who applied: profile, resume, and fit for each requirement
- **Ask someone for an intro:** Elip writes to them and sets up the first call
- **Move people through stages,** and add notes and next steps
- **See your calls** and change your call hours

## Try asking

- "Set up a role for a support lead. Here is the job description."
- "Who are the strongest people for my designer role, and what is missing in each?"
- "Ask the first one for an intro. Show me what you will send."
- "What needs me today?"

## What waits for your yes

Elip shows you the whole thing first, and goes ahead only when you say yes, before it:

- publishes a post
- asks a candidate for an intro, or sends them an answer or a next step
- closes a role

Three things work differently:

- **A live role's pay, place or requirements** change right away, and its public page shows a new pay or place.
- **Passing on a candidate** sends nothing at first. Elip asks you about a rejection, and sends a short no if you don't answer its reminder.
- **Offers and rejections** are answered by email or in the app, not through your assistant.

## New to Elip?

A company's access starts with a [call](https://cal.com/gl-elip/x?utm_source=github&utm_content=plugin). After that, Elip is the same everywhere: it shares your roles, candidates and decisions with your email and the [hiring app](https://hiring.tryelip.ai), so you can start in one and carry on in another.

## Install

### Claude Code

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-hiring@elip
```

Then run `/mcp`, pick `elip-hiring` and sign in. You also get these commands:

| Command | What it does |
| :--- | :--- |
| `/elip-hiring:roles` | Open, change, publish or close a role |
| `/elip-hiring:candidates` | Review candidates, move them, add notes and ask for intros |
| `/elip-hiring:status` | See where your roles and calls stand |
| `/elip-hiring:inbox` | See what needs you and answer it |

### Claude on the web and desktop

Open [Connectors](https://claude.ai/customize/connectors), select **Add**, then **Add custom connector**, and paste `https://hiring.mcp.tryelip.ai/mcp`. On Team and Enterprise plans, an owner adds it first.

### ChatGPT

Open [Plugins](https://chatgpt.com/plugins), select the plus button, then **Add custom MCP server**. Paste `https://hiring.mcp.tryelip.ai/mcp` and choose OAuth. Your workspace may not allow this.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "elip-hiring": { "url": "https://hiring.mcp.tryelip.ai/mcp" } } }
```

### VS Code

```bash
code --add-mcp '{"name":"elip-hiring","type":"http","url":"https://hiring.mcp.tryelip.ai/mcp"}'
```

### Any other app

Look for "custom connector" or "MCP server" in its settings and paste `https://hiring.mcp.tryelip.ai/mcp`. The app needs to support Streamable HTTP and OAuth sign-in.

## Sign in

You sign in once, on Elip's own page, and approve the app. The app never sees your password, and it can reach only what your own account can. If your account is of the other kind, sign-in refuses it and links to the right connector.

To disconnect, remove Elip in your app's connector settings.

## Your data

Through this connection your assistant can read your company's roles, candidates and calls, and act on them as you. It sees only what your company already sees in Elip about candidates for its own roles. Call recordings and transcripts stay in the app.

What you ask, and what Elip returns, pass through your AI app. What that app does with them is up to its maker's terms. The plugin itself is written instructions and the address of Elip's server: it runs no code on your computer.

Elip uses AI to rank and summarise candidates, and it can be wrong. Read the profile yourself: your team makes every hiring decision.

The [Privacy Policy](https://tryelip.ai/privacy) says what Elip keeps, for how long and how to delete it. The [Terms](https://tryelip.ai/terms) apply to your use of Elip.

## Help

- **Sign-in is refused:** the account is of the other kind. Follow the link on that page to the right connector.
- **The tools stop answering:** remove Elip in your app's connector settings, add it again and sign in.
- **Anything else:** email [gaurav@tryelip.ai](mailto:gaurav@tryelip.ai) or see [Contact](https://tryelip.ai/contact). A person reads every message.

Looking for a job? Use [Elip for Jobs](https://github.com/tryTejasAI/elip-plugin/tree/main/plugins/elip-jobs#readme). [MIT license](./LICENSE).
