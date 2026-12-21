# Publishing the Elip connectors

Two remote MCP servers (streamable HTTP, OAuth 2.1 with dynamic client registration):

- **Elip for Jobs**: `https://mcp.tryelip.ai/mcp`, registry name `ai.tryelip/jobs`, file `registry/jobs/server.json`
- **Elip for Hiring**: `https://hiring.mcp.tryelip.ai/mcp`, registry name `ai.tryelip/hiring`, file `registry/hiring/server.json`

Checked against the live docs on 2026-12-21. Nothing here has been submitted or published.

Before anything: both URLs must answer an unauthenticated `POST /mcp` with `401` and a
`WWW-Authenticate: Bearer resource_metadata=...` header. On 2026-12-21 the Jobs URL did;
`hiring.mcp.tryelip.ai` returned no response at all, so it is not deployed yet. Do not submit Hiring until it is.

## a. Official MCP Registry

Docs: https://modelcontextprotocol.io/registry/quickstart, https://modelcontextprotocol.io/registry/authentication,
https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/generic-server-json.md

The name `ai.tryelip/...` is reverse-DNS of `tryelip.ai`, so you prove you own the domain `tryelip.ai` (DNS, not GitHub).

1. Install the CLI: `brew install mcp-publisher`
   (or `curl -L "https://github.com/modelcontextprotocol/registry/releases/latest/download/mcp-publisher_$(uname -s | tr '[:upper:]' '[:lower:]')_$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/').tar.gz" | tar xz mcp-publisher && sudo mv mcp-publisher /usr/local/bin/`).
   Check with `mcp-publisher --help`.
2. Generate a key (on macOS use Homebrew `openssl@3`; the system LibreSSL cannot make Ed25519 keys):
   `openssl genpkey -algorithm Ed25519 -out key.pem`
   Keep `key.pem` private. Never commit it.
3. Print the public key in base64:
   `openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64`
4. In the DNS for `tryelip.ai`, add one TXT record at the apex (host `@`, not a subdomain or selector):
   - name: `tryelip.ai`
   - value: `v=MCPv1; k=ed25519; p=<base64 public key from step 3>`
   The registry ignores records under selectors such as `_mcp-auth.tryelip.ai`.
5. Check it resolved: `dig TXT tryelip.ai +short`
6. Get the private key (32-byte seed) as hex for login. The official docs say only "hex-encoded private key"; these two openssl one-liners (steps 3 and 6) were run locally and give a 44-char base64 key and a 64-char hex seed, but the docs do not spell them out, so if login rejects the key, run `mcp-publisher login dns --help`:
   `openssl pkey -in key.pem -noout -text | grep -A3 priv: | tail -n +2 | tr -d ' :\n'`
7. Log in:
   `MCP_PRIVATE_KEY="<hex from step 6>" mcp-publisher login dns --domain tryelip.ai`
   (`--private-key-file <file>` also works.) One login covers both `ai.tryelip/jobs` and `ai.tryelip/hiring`.
8. Publish Jobs: `cd registry/jobs && mcp-publisher publish`
9. Publish Hiring (after its host is live): `cd registry/hiring && mcp-publisher publish`
10. Verify:
    - `curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=ai.tryelip"` lists both names.
    - `curl "https://registry.modelcontextprotocol.io/v0.1/servers/ai.tryelip%2Fjobs/versions/latest"`

Notes:
- The registry checks you own the namespace, not that the remote URL works.
- `description` is capped at 100 characters, `title` at 100. Each new publish needs a higher `version`.
- If login fails with a stale-record error after rotating keys, remove the old TXT record.
- The registry is in preview; data resets are possible.

## b. Claude connectors directory

Docs: https://claude.com/docs/connectors/building/submission and
https://claude.com/docs/connectors/building/review-criteria and
https://claude.com/docs/connectors/building/authentication and
policy https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy

1. Open https://claude.ai/directory/manage (paid Claude plan needed), choose **Submit new**, then **MCP connector**. Submit each connector separately.
2. Before you start, test each server as a custom connector in Claude and call every tool. The **Test & launch** step asks you to confirm this.
3. Fill the steps in this order: Connection (paste the URL) → Tools (auto-synced; fix any flagged for missing title/annotation) → Listing → Use cases → Company → Authentication → Data handling → Test & launch → Compliance (seven acknowledgments) → Review and submit.
4. After submit, Anthropic scans it and by default lists it as a Community connector. Press **Publish** in the portal. Escalations: `mcp-review@anthropic.com`.

Portal limits: name ≤100 characters, one-liner ≤200, description ≤2,000, 1 to 5 categories, plus documentation URL, privacy URL, support contact, icon (use `assets/logo.png`), URL slug (permanent once published).

Authentication step: choose OAuth with dynamic client registration (`oauth_dcr`). Our authorization server must accept the redirect `https://claude.ai/api/mcp/auth_callback` and loopback `http://localhost/callback` and `http://127.0.0.1/callback` with any port, support S256 PKCE, accept form-encoded `/token`, and answer discovery, registration and token within 10 s.

### Elip for Jobs: paste-ready

- Name: `Elip for Jobs`
- One-liner (≤200): `Find jobs that fit you, tailor your resume, and track applications and replies with Elip, your AI career agent.`
- Description (≤2,000):
  ```
  Elip for Jobs connects Claude to your Elip career profile. Ask Claude to search for roles that match your background, read a job in full, and tailor your resume to it as a PDF. Claude can also show where your applications stand, what is waiting on you, and send your replies to Elip.

  Elip remembers your profile, preferences and past searches, so each conversation starts where the last one stopped. Actions that change something, such as saving a job or sending a reply, are marked as such so Claude can ask you first.

  You sign in with your Elip account. Elip only uses what the tools need and does not read your other Claude conversations or files.
  ```
- Categories: Jobs and careers; Productivity (pick the closest the portal offers)
- Example prompts:
  1. `What is waiting on me in Elip right now?`
  2. `Find product design roles in Berlin that match my profile and show me the top three.`
  3. `Tailor my resume to the second role and give me the PDF.`
- Documentation URL: `https://github.com/tryTejasAI/elip-plugin/tree/main/plugins/elip-jobs`
- Privacy URL: `https://tryelip.ai/privacy`
- Support contact: `<support email>`
- Company: Elip, `https://tryelip.ai`
- Reads data and writes data: both.

### Elip for Hiring: paste-ready

- Name: `Elip for Hiring`
- One-liner (≤200): `Run your hiring pipeline with Elip: see roles and candidates, read a person's profile, and act on intros and follow-ups.`
- Description (≤2,000):
  ```
  Elip for Hiring connects Claude to your team's Elip hiring workspace. Ask Claude which roles are open, who is in each pipeline, what a candidate's profile and history look like, and what needs your attention.

  Claude can also act for you: send an intro, move a candidate, or follow up by mail. Read-only lookups, ordinary actions and irreversible actions are separate tools, and each is annotated so Claude asks before anything that cannot be undone.

  You sign in with your Elip hiring account and see only your own team's roles and candidates. Hiring decisions stay with you: Elip prepares and sends, you decide.
  ```
- Categories: Recruiting and HR; Productivity
- Example prompts:
  1. `What is the status of my open roles?`
  2. `Show me the pipeline for the backend engineer role and who needs a reply.`
  3. `Give me the full profile for the second candidate, then draft a follow-up.`
- Documentation URL: `https://github.com/tryTejasAI/elip-plugin/tree/main/plugins/elip-hiring`
- Privacy URL: `https://tryelip.ai/privacy`
- Support contact: `<support email>`
- Company: Elip, `https://tryelip.ai`

### Review criteria and where we stand

Cited from the review-criteria page and the directory policy (§ numbers are the policy's).

- Every tool has a `title` and `readOnlyHint`/`destructiveHint`: stated as done. Portal flags any miss.
- Tool names ≤64 characters (§5C): names are short; confirm in the Tools step.
- Separate read and write tools; no catch-all request tool: Hiring has `hiring_read`, `hiring_act`, `hiring_irreversible` split by effect. Confirm none of them takes a freeform endpoint or method.
- Descriptions must describe, not instruct Claude, and match behavior (§2): `reply_to_elip`, `get_skill` and the skill text should be read once for instruction-style wording ("always call X").
- OAuth 2.0 with trusted certificates (§5D) and Streamable HTTP (§5F): we meet both. Jobs host already returns the 401 + `resource_metadata` shape Claude needs. Its protected-resource document lists `authorization_servers: ["https://mcp.tryelip.ai/mcp"]`, which is the MCP URL itself; confirm that URL serves RFC 8414/OIDC discovery, because Claude uses only the first entry.
- Actionable errors, no generic 500s; reasonable response size (§5A–B): to confirm by calling every tool.
- Own first-party API, server domain matches the service: met (`tryelip.ai`).
- No data collection beyond need; never read Claude memory, history or files (§1E, §1G): as stated; keep it true.
- Privacy policy URL, verified support contact and docs (§3A–C): privacy URL exists. **Support email is a placeholder.** Docs are the GitHub plugin READMEs (a public page on tryelip.ai would be stronger).
- Test account with sample data and at least three working example prompts (§3D–E): prompts above. **A seeded test account for each connector is needed** (a reviewer emails for it; no credentials in the portal).
- Hiring is a high-risk area in Anthropic's usage policy (§1A–B, "other areas" language): may need human-in-the-loop and plain disclosure. The copy above says Elip prepares and a person decides; make sure the product matches.
- Unsupported: money transfer, AI image/video/audio generation: not applicable.
- No advertising or sponsored content (§4C): not applicable.

## c. Cursor and ChatGPT

### Cursor

Sources: https://cursor.com/marketplace (its Publish button links to https://cursor.com/marketplace/publish), https://cursor.com/docs/plugins. The docs URL redirected to an unrelated host when fetched, so read it in your browser. Cursor's own submission requirements were not retrievable; the details below are from the page links and forum reports and need a check on the form.

1. Cursor ships plugins, not bare servers. This repo already has a `plugin.json`; the manifest Cursor expects is `.cursor-plugin/plugin.json`, plus `.cursor-plugin/marketplace.json` for a multi-plugin repo. Confirm those exist on the branch that carries the root manifests before submitting.
2. Test locally from `~/.cursor/plugins/local`.
3. Submit at https://cursor.com/marketplace/publish (repo URL, plugin name). Review is manual and, per forum reports, can take weeks with no status page.
4. Community alternative: https://cursor.directory ("Submit a Plugin"), listed by staff on the forum as the usual route for most plugins.
5. Text to reuse: the Jobs and Hiring names, one-liners and descriptions in section b. Cursor `mcp.json` entries are `{"url": "https://mcp.tryelip.ai/mcp"}` and `{"url": "https://hiring.mcp.tryelip.ai/mcp"}`.

### ChatGPT apps

Source: https://developers.openai.com/apps-sdk/deploy/submission (apps are now submitted as plugins).

1. Open https://platform.openai.com/plugins. The organization owner submits (others need **Apps Management Write**). Complete individual or business identity verification in organization settings first.
2. **Upload new or existing plugin**: choose the verified developer identity, upload a ZIP. The ZIP needs `name`, `version`, `description`, `author.name`, and `interface` with `displayName` (≤30 chars), `shortDescription` (≤30), `longDescription` (≤4000), `developerName` (≤80), `category`, `capabilities`, plus `logo` and `composerIcon` (square, ≥48 px). No credentials or secrets in the ZIP.
3. **MCPs** tab: Connect, confirm URL and auth, complete domain verification by serving the exact challenge token as plain text at `/.well-known/openai-apps-challenge` on the host, wait for the tool scan. One MCP server per plugin, so Jobs and Hiring are two plugins.
4. **Review details**: `websiteURL`, `supportURL`, `privacyPolicyURL`, `termsOfServiceURL` (all HTTPS), five positive test cases (each with `tools_triggered` and `expected_behavior`), three negative test cases, a `demo_recording_url` video, and reviewer credentials for a test account without MFA, email or SMS codes, or magic links.
5. **Submit for review**, tick the attestations, then **Publish plugin** after approval.
6. Text: `displayName` `Elip for Jobs` / `Elip for Hiring`; `shortDescription` ≤30 chars, e.g. `Jobs and resumes with Elip` / `Hiring pipeline with Elip`; long description from section b; up to three `defaultPrompt` starters from the example prompts.

What we may not meet: **a terms of service URL** (only privacy is listed), the **demo video**, the **test cases**, a **reviewer account that skips email/magic-link login** (Elip sign-in may use an emailed code, which OpenAI rules out), and the `/.well-known/openai-apps-challenge` route on both hosts. OpenAI also does not accept static tokens or fixed headers; we use OAuth, which is accepted. Check the OAuth block needs `authorizationUrl`, `tokenUrl` and `client.mode` in `.mcp.json`.

## d. Directories that pick the servers up from the registry

- The registry is meant to be read by downstream aggregators and marketplaces, which pull `GET /v0.1/servers` about hourly: https://modelcontextprotocol.io/registry/about and https://modelcontextprotocol.io/registry/registry-aggregators
- Claude's directory, Cursor and ChatGPT are separate submissions (sections b and c); publishing to the registry does not list you there.
- Third-party catalogs are not named in the official docs, so nothing here promises which ones will index it. After step 10, search for "Elip" on the catalogs you care about, and submit by hand where one is missing.
