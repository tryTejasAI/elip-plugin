# Elip for Jobs

Look for work in the chat you already use. [Elip](https://tryelip.ai) finds jobs that fit you and says why each one fits. This plugin connects your Elip account to your AI assistant.

## What it can do

- **Find jobs that fit you,** and read any of them in full
- **Tailor your resume** to a job and export it as a PDF
- **Apply for you,** where the company hires through Elip
- **Follow your applications,** and show what is waiting for you
- **Reply to Elip** about an intro
- **Update your profile** and what you are looking for

## Try asking

- "Find me backend jobs that fit my resume, and tell me why each one fits."
- "Tailor my resume to the second one and show me what you changed."
- "Which of my applications are waiting on me?"
- "I only want remote roles now. Update my preferences."

## What waits for your yes

Your assistant should ask you before it applies, replies or deletes anything. Read what it shows you first: Elip does it as soon as the assistant asks.

Elip never applies in bulk or on its own. It sends an application only to a company that hires through Elip.

## New to Elip?

Create your account at [dashboard.tryelip.ai](https://dashboard.tryelip.ai/), then connect. Give your assistant your resume and a few answers, and it can set you up in the chat. Candidates use Elip free. Elip is for people aged 18 and over.

## Install

### Claude Code

```text
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip-jobs@elip
```

Then run `/mcp`, pick `elip-jobs` and sign in. You also get these commands:

| Command | What it does |
| :--- | :--- |
| `/elip-jobs:jobs` | Find jobs and internships, read them, save or pass |
| `/elip-jobs:applications` | Track, update, send or withdraw applications |
| `/elip-jobs:resume` | Review, tailor, upload or export your resume |
| `/elip-jobs:profile` | Read or change your profile and job preferences |
| `/elip-jobs:status` | See where your applications stand |
| `/elip-jobs:inbox` | Read what Elip is waiting on and reply |

### Claude on the web and desktop

Open [Connectors](https://claude.ai/customize/connectors), select **Add**, then **Add custom connector**, and paste `https://mcp.tryelip.ai/mcp`. On Team and Enterprise plans, an owner adds it first.

### ChatGPT

Open [Plugins](https://chatgpt.com/plugins), select the plus button, then **Add custom MCP server**. Paste `https://mcp.tryelip.ai/mcp` and choose OAuth. Your workspace may not allow this.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "elip-jobs": { "url": "https://mcp.tryelip.ai/mcp" } } }
```

### VS Code

```bash
code --add-mcp '{"name":"elip-jobs","type":"http","url":"https://mcp.tryelip.ai/mcp"}'
```

### Hermes Agent

```bash
hermes mcp add elip-jobs --url https://mcp.tryelip.ai/mcp --auth oauth
```

This adds the connector. Complete the browser sign-in, then start a new session or run `/reload mcp`.

### Any other app

Look for "custom connector" or "MCP server" in its settings and paste `https://mcp.tryelip.ai/mcp`. The app needs to support Streamable HTTP and OAuth sign-in.

## Sign in

You sign in once, on Elip's own page, and approve the app. The app never sees your password, and it can reach only what your own account can. If your account is of the other kind, sign-in refuses it and links to the right connector.

To disconnect, remove Elip in your app's connector settings.

## Your data

Through this connection your assistant can read and change your profile, job preferences and resume. It can read your jobs, applications and messages from Elip, and send Elip a message or a file you give it.

What you ask, and what Elip returns, pass through your AI app. What that app does with them is up to its maker's terms. The plugin itself is written instructions and the address of Elip's server: it runs no code on your computer.

Elip uses AI to match jobs to you, and it can be wrong. Employers make every hiring decision.

The [Privacy Policy](https://tryelip.ai/privacy) says what Elip keeps, for how long and how to delete it. The [Terms](https://tryelip.ai/terms) apply to your use of Elip.

## Help

- **Sign-in is refused:** the account is of the other kind. Follow the link on that page to the right connector.
- **The tools stop answering:** remove Elip in your app's connector settings, add it again and sign in.
- **Anything else:** email [gaurav@tryelip.ai](mailto:gaurav@tryelip.ai) or see [Contact](https://tryelip.ai/contact). A person reads every message.

Hiring? Use [Elip for Hiring](https://github.com/tryTejasAI/elip-plugin/tree/main/plugins/elip-hiring#readme). [MIT license](./LICENSE).
