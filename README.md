<img src="./assets/logo.png" alt="Elip" width="72">

# Elip for Claude, ChatGPT and other AI apps

[Elip](https://tryelip.ai) is an AI recruiter. It helps people find jobs that fit them, and helps companies find people who fit their roles. These two plugins connect your Elip account to your AI assistant, so you can do that work in the chat you already use.

| | For | Address |
| :--- | :--- | :--- |
| [**Elip for Jobs**](#elip-for-jobs) | People looking for a job | `https://mcp.tryelip.ai/mcp` |
| [**Elip for Hiring**](#elip-for-hiring) | Hiring teams | `https://hiring.mcp.tryelip.ai/mcp` |

Using Claude Code? Install from the section for your plugin. For any other app, see [Connect another app](#connect-another-app).

## Elip for Jobs

Look for work in the chat you already use. [Elip](https://tryelip.ai) finds jobs that fit you and says why each one fits. This connects your Elip account to your AI assistant.

**It can:**

- **Find jobs that fit you,** and read any of them in full
- **Tailor your resume** to a job and export it as a PDF
- **Apply for you,** where the company hires through Elip
- **Follow your applications,** and show what is waiting for you
- **Reply to Elip** about an intro
- **Update your profile** and what you are looking for

**Try asking:**

- "Find me backend jobs that fit my resume, and tell me why each one fits."
- "Tailor my resume to the second one and show me what you changed."
- "Which of my applications are waiting on me?"
- "I only want remote roles now. Update my preferences."

**What waits for your yes.** Your assistant should ask you before it applies, replies or deletes anything. Read what it shows you first: Elip does it as soon as the assistant asks.

Elip never applies in bulk or on its own. It sends an application only to a company that hires through Elip.

**New to Elip?** Create your account at [dashboard.tryelip.ai](https://dashboard.tryelip.ai/), then connect. Give your assistant your resume and a few answers, and it can set you up in the chat. Candidates use Elip free. Elip is for people aged 18 and over.

**Install in Claude Code:**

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

## Elip for Hiring

Work with [Elip](https://tryelip.ai), your AI recruiter, in the chat you already use. This connects your company's Elip account to your AI assistant.

**It can:**

- **Set up a role** with Elip from a line, a link or a whole job description, and change it later
- **Show your open roles** and what needs you
- **Review people** Elip ranks and those who applied: profile, resume, and fit for each requirement
- **Find a person** by name, title, company, LinkedIn, GitHub or application id, and those who applied or are in your pipeline by email or phone too. If several fit, your assistant should ask which one you mean
- **Ask someone for an intro:** Elip writes to them and sets up the first call
- **Move people through stages,** and add notes and next steps
- **See your calls** and change your call hours

**Try asking:**

<<<<<<< HEAD
- "Set up a role for a support lead. Here is the job description."
- "Who are the strongest people for my designer role, and what is missing in each?"
- "Draft an intro to the first one. I want to read it before it goes."
- "What needs me today?"
=======
#### Hermes Agent

```bash
hermes mcp add elip-jobs --url https://mcp.tryelip.ai/mcp --auth oauth
```

This adds the Jobs connector. Complete the browser sign-in, then start a new session or run `/reload mcp`.

#### Claude.ai, Claude Desktop, ChatGPT
>>>>>>> d1300fe (docs: add Hermes Agent MCP install commands (#3))

**What happens at once, and what waits.** What writes to a candidate waits for your yes, and so does publishing, closing or changing a live role. The rest happens at once: look-ups, drafts, notes, a person's stage unless it is a pass, your call hours and days you keep free. A live role's new pay or place also goes at once and shows publicly.

Also:

- **An intro** is mailed without showing you its words. To read it first, ask for a draft.
- **Passing on a candidate** sends nothing at first. Elip asks you about a rejection, and sends a short no if you don't answer its reminder.
- **An offer, or a rejection with its reasons,** goes only on your own yes, given in the app or by email, not through your assistant.
- **Intros through your assistant** stop for the day once 30 have started (India time). The app and email have no such limit.
- **No calendar connected?** The answer gives you the link to connect Google Calendar, Calendly or Cal.com.

**New to Elip?** A company's access starts with a [call](https://cal.com/gl-elip/x?utm_source=github&utm_content=plugin). After that, Elip is the same everywhere: it shares your roles, candidates and decisions with your email and the [hiring app](https://hiring.tryelip.ai), so you can start in one and carry on in another.

**Install in Claude Code:**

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

## Connect another app

Use the address of your connector from the table at the top.

- **Claude on the web and desktop:** open [Connectors](https://claude.ai/customize/connectors), select **Add**, then **Add custom connector**, and paste the address. On Team and Enterprise plans, an owner adds it first.
- **ChatGPT:** open [Plugins](https://chatgpt.com/plugins), select the plus button, then **Add custom MCP server**. Paste the address and choose OAuth. Your workspace may not allow this.
- **Cursor and VS Code:** copy the set-up from [Elip for Jobs](./plugins/elip-jobs/README.md#cursor) or [Elip for Hiring](./plugins/elip-hiring/README.md#cursor).
- **Hermes Agent:** copy the `hermes mcp add` command from [Elip for Jobs](./plugins/elip-jobs/README.md#hermes-agent) or [Elip for Hiring](./plugins/elip-hiring/README.md#hermes-agent).
- **Any other app:** look for "custom connector" or "MCP server" in its settings. The app needs to support Streamable HTTP and OAuth sign-in.

## Sign in

You sign in once, on Elip's own page, and approve the app. The app never sees your password, and it can reach only what your own account can. If your account is of the other kind, sign-in refuses it and links to the right connector.

To disconnect, remove Elip in your app's connector settings.

## Your data

What you ask, and what Elip returns, pass through your AI app. What that app does with them is up to its maker's terms. The plugins themselves are written instructions and the addresses of Elip's servers: they run no code on your computer.

Elip uses AI to match, rank and summarise, and it can be wrong. People at the employer make every hiring decision.

The [Privacy Policy](https://tryelip.ai/privacy) says what Elip keeps, for how long and how to delete it. The [Terms](https://tryelip.ai/terms) apply to your use of Elip.

## Help

- **Sign-in is refused:** the account is of the other kind. Follow the link on that page to the right connector.
- **The tools stop answering:** remove Elip in your app's connector settings, add it again and sign in.
- **Anything else:** email [gaurav@tryelip.ai](mailto:gaurav@tryelip.ai) or see [Contact](https://tryelip.ai/contact). A person reads every message.
- **More to read:** [Elip for AI agents](https://tryelip.ai/agents), and [How to work with Elip](https://tryelip.ai/agents/hiring) for an agent helping someone who hires.

[MIT license](./LICENSE)
