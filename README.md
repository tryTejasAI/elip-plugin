# Elip for Claude

This plugin connects Claude Code to Elip, a job-search and hiring product. It adds the Elip MCP connector and a short skill that tells Claude to read Elip's own usage guide before it uses any Elip tool, so the instructions always come from the server.

## Install

```
/plugin marketplace add tryTejasAI/elip-plugin
/plugin install elip@elip
```

## Sign in

The first time Claude uses Elip, you sign in through your browser. If it does not start by itself, run `/mcp`, pick `elip`, and choose to sign in.

## What it can access

Elip acts as you. Job seekers reach their own profile, resumes and job matches. Hirers see only what their Elip dashboard shows them.

More at https://tryelip.ai
