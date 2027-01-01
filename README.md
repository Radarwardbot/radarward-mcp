# Radarward MCP

Connect Claude, Cursor and other AI assistants to [Radarward](https://radarward.com). Your assistant can read the state of your websites and, if you allow it, start scans, manage monitoring, change settings and apply the WordPress fixes you approve.

| | |
| --- | --- |
| **Endpoint** | `https://radarward.com/api/mcp` |
| **Transport** | Streamable HTTP (POST), stateless |
| **Sign-in** | OAuth with your Radarward account, or an API key: `Authorization: Bearer YOUR_KEY` |
| **Access** | Read, or read and write. You choose when you connect |
| **Tools** | 75: 32 read, 43 write |
| **Availability** | Reading is free on every plan. [Write access on Pro and above](#availability-and-limits) |

Radarward hosts the server, so there is nothing to deploy. This repository contains documentation and client configuration only, not the source code of the service. The server is listed in the [MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.Radarwardbot) as `io.github.Radarwardbot/radarward`.

> For everything else about Radarward, including documentation, roadmap and feedback, see the [main repository](https://github.com/Radarwardbot/radarward).

**Contents:** [What is Radarward?](#what-is-radarward) · [Quick start](#quick-start) · [Setup with an API key](#setup-with-an-api-key) · [Access](#access) · [Tools](#tools) · [Availability and limits](#availability-and-limits) · [What MCP cannot do](#what-mcp-cannot-do) · [Security](#security) · [Troubleshooting](#troubleshooting)

## What is Radarward?

**Monitor. Protect. Grow.** Your 24/7 AI agent for SEO, uptime and security.

[Radarward](https://radarward.com) monitors websites around the clock. Its agent, Radarwardbot, finds problems, shows the evidence, puts them in order of importance and explains how to fix them.

- **Uptime:** outage checks with confirmation, content checks, SSL expiry, scheduled job (heartbeat) monitoring
- **Technical SEO:** indexing blocks, titles and descriptions, broken links, redirects, structured data, changes between scans
- **Security:** passive checks of HTTPS, security headers, cookies, email DNS records and known vulnerabilities. With the WordPress plugin or our PHP or Node.js agent, also hidden malicious files on your server
- **Speed:** mobile speed score and Core Web Vitals
- **AI search visibility:** AI crawler access, llms.txt, whether AI answers mention your brand and which competitors they name, and visits by AI bots from your server logs
- **AI answer alerts:** questions where your brand disappeared or was overtaken since the previous answer, and statements in AI answers that your own pages contradict
- **Google keywords:** average position, clicks and impressions for the searches you follow, from your own Search Console data. Nothing is estimated
- **Competitors:** one list per site. Each competitor is compared on technical SEO, response time and uptime, and looked for in your AI answers
- **Site memory:** a timeline of changes, issues, fixes and outages, fixes verified by a second read, and an agent readiness score
- **Fix steps for your platform:** WordPress, Shopify, Webflow and Wix
- **Reports and alerts:** scheduled reports, email digests, Telegram and webhooks

Radarwardbot scans only sites whose ownership is verified, and it follows robots.txt.

No account yet? The free, keyless [radarward-skills](https://github.com/Radarwardbot/radarward-skills) runs a one-time check from your agent.

For a one-time, keyless check from your terminal, use the open-source [Radarward CLI](https://github.com/Radarwardbot/radarward-cli): `npx radarward example.com`. In GitHub Actions, use [radarward-action](https://github.com/Radarwardbot/radarward-action), also on [GitHub Marketplace](https://github.com/marketplace/actions/radarward-site-check).

## Quick start

You need a free Radarward account, as its owner or an admin. Add the server; your browser opens, you sign in and choose whether the app can only read. There is no key to copy. Write access is [included on Pro and above](#availability-and-limits).

**Claude** (web and desktop): open Settings, then Connectors. Choose "Add custom connector" and paste:

```text
https://radarward.com/api/mcp
```

**Claude Code:** run this, then type `/mcp` in Claude Code and choose radarward to sign in.

```bash
claude mcp add --transport http radarward https://radarward.com/api/mcp
```

**Cursor:** [Add to Cursor](https://cursor.com/en/install-mcp?name=radarward&config=eyJ1cmwiOiJodHRwczovL3JhZGFyd2FyZC5jb20vYXBpL21jcCJ9), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "radarward": {
      "url": "https://radarward.com/api/mcp"
    }
  }
}
```

Connected apps are listed on the Integrations page of your dashboard. Disconnect one there and it stops working immediately.

Then ask:

- "Summarize the state of my sites in Radarward."
- "What should I fix first on example.com, and how?"
- "Did we have any downtime in the last 30 days? What caused it?"
- "What changed on the site before traffic dropped last week?"
- "Which keywords moved this month, and what changed on the site around then?"
- "Did an AI answer say anything about us that our site contradicts?"
- "How do we compare with our competitors, and which checks do they pass that we don't?"
- "Is anything blocking AI bots from reading the site?"
- "I fixed the missing titles. Start a new scan." *(write access)*
- "Send me a report every Monday at 09:00." *(write access)*
- "Which WordPress plugins need an update? Update the first one." *(write access)*

## Setup with an API key

Use a key for apps that cannot open a browser sign-in, for scripts and for shared servers.

1. [Log in](https://radarward.com/login) and open the Integrations page.
2. Create an API key and choose its access: **Read only**, or **Read and write**.
3. Copy the key right away. It is shown only once.

Replace `YOUR_KEY` with your own key. Ready-made files are in [`examples/`](examples).

### Claude Code

```bash
claude mcp add --transport http radarward https://radarward.com/api/mcp --header "Authorization: Bearer YOUR_KEY"
```

Add `--scope user` to make it available in all your projects, and check the connection with `claude mcp get radarward`.

To share the setup in a project, copy [`examples/claude-code.json`](examples/claude-code.json) to `.mcp.json` in the project root. It reads the key from the `RADARWARD_API_KEY` environment variable, so the key never enters your repository:

```json
{
  "mcpServers": {
    "radarward": {
      "type": "http",
      "url": "https://radarward.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${RADARWARD_API_KEY}"
      }
    }
  }
}
```

### Claude Desktop

`claude_desktop_config.json` starts local servers only, so this configuration uses the third-party [`mcp-remote`](https://github.com/geelen/mcp-remote) bridge and needs Node.js. Add [`examples/claude-desktop.json`](examples/claude-desktop.json) to the file and restart Claude Desktop:

```json
{
  "mcpServers": {
    "radarward": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://radarward.com/api/mcp",
        "--header",
        "Authorization:${RADARWARD_AUTH}"
      ],
      "env": {
        "RADARWARD_AUTH": "Bearer YOUR_KEY"
      }
    }
  }
}
```

Do not put a space after the colon in `Authorization:${RADARWARD_AUTH}`; spaces inside `npx` arguments can break on Windows.

The custom connector in the [quick start](#quick-start) needs neither Node.js nor a key. Requests then come from Anthropic's servers instead of your computer. Details: [Claude help center](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp)

### Cursor

Add [`examples/cursor-mcp.json`](examples/cursor-mcp.json) to `~/.cursor/mcp.json` for all projects, or to `.cursor/mcp.json` for one project:

```json
{
  "mcpServers": {
    "radarward": {
      "url": "https://radarward.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_KEY"
      }
    }
  }
}
```

In a project file, use an environment variable instead of the key: `"Bearer ${env:RADARWARD_API_KEY}"`.

### Codex

Add [`examples/codex-config.toml`](examples/codex-config.toml) to `~/.codex/config.toml` and put the key in the `RADARWARD_API_KEY` environment variable:

```toml
[mcp_servers.radarward]
url = "https://radarward.com/api/mcp"
bearer_token_env_var = "RADARWARD_API_KEY"
```

### Without a client

```bash
curl https://radarward.com/api/mcp \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_sites","arguments":{}}}'
```

## Access

| Connection or key | Read tools | Write tools |
| --- | --- | --- |
| **Read only** | Yes | No |
| **Read and write** | Yes | Yes |
| Any key created before write access launched on 26 December 2026 | Yes | No |

- **Reading is free on every plan. Write access is [included on Pro and above](#availability-and-limits).**
- **Existing keys stay read-only on MCP.** Once your account has write access, create a new **Read and write** key in the dashboard and replace the old one in your client.
- A connection or key with write access acts on behalf of the person who made it, with that person's *current* role. If they leave the team or their account is closed, it can no longer write.
- An app connected with sign-in stops working completely when the person who connected it leaves the team or is no longer an owner or admin.
- Owners and admins can use every write tool. Members cannot delete sites or change notifications.

## Tools

Get a `siteId` from `list_sites` first; the other IDs come from the matching `list_` or `get_` tool. The last column shows example arguments. Your client fills these in, so you can simply ask in plain language.

MCP and the read API are free on every plan, and write access is included on Pro and above. A few tools belong to a feature that has to be enabled for your account, such as WordPress or heartbeat monitoring. If a tool is not enabled, it returns a message that says so.

### Read tools

| Tool | What it returns | Example arguments |
| --- | --- | --- |
| `get_account` | Your account's limits, today's and this month's usage, and what this key may do | `{}` |
| `list_sites` | All sites in the account with state, health score and last check time | `{}` |
| `get_site_status` | Uptime state, health score, 30-day score history, open findings by severity, redirect scope, and whether the public status page is on, with its address | `{"siteId":"SITE_ID"}` |
| `get_verification` | Ownership verification status and instructions (DNS record, meta tag, file) | `{"siteId":"SITE_ID"}` |
| `list_scans` | Recent scans, whether one is running, and why the score changed | `{"siteId":"SITE_ID"}` |
| `get_action_plan` | Most important open issues in priority order, with score impact and a ready fix | `{"siteId":"SITE_ID","limit":5}` |
| `list_findings` | Findings by severity, 100 per page. Filter by `severity` and `status` (`open`, `ignored`, `fixed`) | `{"siteId":"SITE_ID","severity":"critical","status":"open"}` |
| `get_finding` | Explanation, fix, affected URLs, evidence and, if written, the site-specific guide. On Shopify, Webflow and Wix it also returns steps for that platform's menus and says when the platform does not allow the change | `{"siteId":"SITE_ID","findingId":"FINDING_ID"}` |
| `list_changes` | Changes between scans in page tags, robots.txt and the sitemap | `{"siteId":"SITE_ID"}` |
| `get_uptime_history` | Last check, 1/7/30-day uptime, recent incidents and their causes | `{"siteId":"SITE_ID"}` |
| `get_performance` | Latest speed measurement, Core Web Vitals and history | `{"siteId":"SITE_ID"}` |
| `get_security` | SSL certificate, security headers, email DNS records, known vulnerabilities, external resources | `{"siteId":"SITE_ID"}` |
| `get_ai_access` | Which AI crawlers can read the site, llms.txt status and a ready llms.txt draft | `{"siteId":"SITE_ID"}` |
| `get_ai_report` | A previously written AI report. `kind`: `summary`, `refresh`, `visibility`, `plan` | `{"siteId":"SITE_ID","kind":"summary"}` |
| `get_ai_visibility` | Tracked questions, whether each answer names your brand, the competitors it names and in what order, brand ranking and cited sources | `{"siteId":"SITE_ID"}` |
| `get_ai_alerts` | Questions where your brand disappeared, lost its citation or was overtaken since the previous answer, and statements your own pages contradict, with both quotes and a suggested fix. The status says when a fact check was skipped. See [limits](#availability-and-limits) | `{"siteId":"SITE_ID"}` |
| `get_keyword_rankings` | Tracked keywords with average Google position, clicks and impressions for the last 14 days compared with the 14 days before, and other searches your site appears for. Add `keyword` for its daily history (`days`). A position Google hasn't reported is `null` | `{"siteId":"SITE_ID","keyword":"deck shoes","days":90}` |
| `list_heartbeats` | Scheduled jobs being watched: status, last ping, next expected ping | `{"siteId":"SITE_ID"}` |
| `list_competitors` | Your site next to its competitors: technical SEO score, response time, uptime and mentions in AI answers, the checks where a competitor is ahead, and competitors suggested from AI answers. Also changes on their tracked pages. A value that has not been measured is empty, not zero | `{"siteId":"SITE_ID"}` |
| `get_change_timeline` | What happened to the site, newest first: changes, possible deploys, issues, fixes, outages and certificates. Filter by date, category, `minSeverity` or `search` | `{"siteId":"SITE_ID","from":"2026-12-01","minSeverity":"medium"}` |
| `get_incident_context` | What changed shortly before an outage or issue; defaults to the current or latest one | `{"siteId":"SITE_ID"}` |
| `get_fix_status` | Open issues, fixes waiting for a second read, verified fixes and their 28-day effect on search traffic when there is enough data | `{"siteId":"SITE_ID"}` |
| `get_ai_search_performance` | AI visibility history per assistant, next to daily data from Google's AI features in Search Console. Assistants that are not tracked are marked as such | `{"siteId":"SITE_ID","days":90}` |
| `get_agent_readiness` | Agent readiness score out of 100, its trend and the next steps by points | `{"siteId":"SITE_ID"}` |
| `get_ai_bot_activity` | AI bot visits from your server logs: response codes, top pages, trend, and what blocks them with steps to fix it | `{"siteId":"SITE_ID","days":30}` |
| `get_log_analysis` | Search bot visits from the latest server log uploaded in the dashboard | `{"siteId":"SITE_ID"}` |
| `list_reports` | Prepared reports, newest first | `{"page":1}` |
| `get_report` | The data of one report and its dashboard address | `{"reportId":"REPORT_ID"}` |
| `list_report_schedules` | Report schedules and the next delivery | `{}` |
| `get_notification_settings` | Email settings, digest frequency, topics, connected team channels with their IDs, and which channel types you can connect | `{}` |
| `get_wordpress` | Plugin connection, waiting updates, suspicious files, backups, firewall and the history of fixes | `{"siteId":"SITE_ID"}` |
| `list_prospect_audits` | Pre-reports prepared for prospective clients; pass `auditId` to read one | `{}` |

### Write tools

These need **Read and write** access. Write access is [included on Pro and above](#availability-and-limits).

| Tool | What it does | Example arguments |
| --- | --- | --- |
| `add_site` | Adds a site within your account's site limit and returns verification instructions | `{"url":"https://example.com","name":"Example"}` |
| `delete_site` | **Permanently** deletes a site and its history. `confirmDomain` must match the domain | `{"siteId":"SITE_ID","confirmDomain":"example.com"}` |
| `check_verification` | Starts an ownership check. `method`: `dns_txt`, `meta_tag`, `file` | `{"siteId":"SITE_ID","method":"dns_txt"}` |
| `start_scan` | Starts a full scan of a verified site | `{"siteId":"SITE_ID"}` |
| `set_finding_status` | Ignores a finding (`ignored`) or reopens it (`open`) | `{"siteId":"SITE_ID","findingId":"FINDING_ID","status":"ignored"}` |
| `set_content_check` | Text that must, or must not, appear on the page during uptime checks. Empty text removes the rule | `{"siteId":"SITE_ID","expectedText":"Add to cart","forbiddenText":""}` |
| `set_status_page` | Turns the public status page on or off. Turning it on again creates a new address. Read the current state with `get_site_status` | `{"siteId":"SITE_ID","enabled":true}` |
| `set_site_revenue` | The monthly revenue figure used to estimate the cost of downtime. `null` clears it | `{"siteId":"SITE_ID","monthlyRevenue":10000}` |
| `set_redirect_scope` | Which redirects scans follow: `host`, `subdomains`, `registrable_domain`. Read the current value with `get_site_status` | `{"siteId":"SITE_ID","redirectScope":"subdomains"}` |
| `save_heartbeat` | Adds or edits a scheduled job monitor and returns its ping URL. Use `periodMinutes` or `cron`, not both | `{"siteId":"SITE_ID","name":"Nightly backup","cron":"0 3 * * *","graceMinutes":30}` |
| `delete_heartbeat` | Deletes a job monitor; its ping URL stops working | `{"siteId":"SITE_ID","heartbeatId":"HEARTBEAT_ID"}` |
| `edit_competitors` | Adds a competitor by domain or page address (`url`) or removes one (`competitorId`). The site has one list, used for the comparison and for AI answers. The first comparison is ready within a few minutes. See [limits](#availability-and-limits) | `{"siteId":"SITE_ID","action":"add","url":"https://competitor.example"}` |
| `request_report` | Prepares a report for the last 7 or 30 days | `{"siteId":"SITE_ID","days":30}` |
| `save_report_schedule` | Schedules reports. `period`: `daily`, `weekly`, `monthly`, `custom`; weekday 1 is Monday | `{"siteId":"SITE_ID","period":"weekly","weekdays":[1],"hour":9,"minute":0}` |
| `change_report_schedule` | Pauses, resumes or deletes a schedule (`pause`, `resume`, `delete`) | `{"scheduleId":"SCHEDULE_ID","change":"pause"}` |
| `update_email_notifications` | Email alerts, digest (`off`, `daily`, `weekly`), topics and recipients. Recipients must be team members; omitted fields stay as they are | `{"digest":"weekly","topics":["critical","outage"]}` |
| `set_channel_topics` | Which topics go to a connected webhook or Telegram channel: `critical`, `outage`, `score`, `jobs`, `tags`, `competitors`, `aiDrop`, `aiFacts` | `{"channelId":"CHANNEL_ID","topics":["critical","outage"]}` |
| `set_channel_enabled` | Turns a connected team channel on or off | `{"channelId":"CHANNEL_ID","enabled":false}` |
| `send_test_notification` | Sends a test to email, or to the given channel | `{"channelId":"CHANNEL_ID"}` |
| `create_ai_report` | Writes an AI report; uses the monthly AI quota. The content plan (`plan`) has its own monthly count instead, see [limits](#availability-and-limits); topics backed by your Search Console searches are marked as evidence. Same `kind` values as `get_ai_report` | `{"siteId":"SITE_ID","kind":"refresh"}` |
| `create_ai_guide` | Writes a site-specific fix guide for a finding; uses the monthly AI quota | `{"siteId":"SITE_ID","findingId":"FINDING_ID"}` |
| `edit_tracked_keywords` | Adds keywords to follow in Google (`keywords`) or removes one (`keywordId`) | `{"siteId":"SITE_ID","action":"add","keywords":["deck shoes","sailing jacket"]}` |
| `edit_ai_questions` | Adds (`question`) or removes (`questionId`) a tracked AI visibility question | `{"siteId":"SITE_ID","action":"add","question":"Which handmade vase shops are good?"}` |
| `edit_ai_rivals` | Older name for `edit_competitors`, kept so existing setups keep working. Adds (`domain`, `name`) or removes (`rivalId`, the same value as `competitorId`) a competitor on the same list | `{"siteId":"SITE_ID","action":"add","domain":"competitor.example"}` |
| `run_ai_visibility` | Asks the tracked questions now; uses your monthly visibility questions | `{"siteId":"SITE_ID"}` |
| `set_ai_visibility_auto` | Turns the automatic measurement on or off. When it is on, the tracked questions are asked twice a calendar month, or once a month on Free | `{"siteId":"SITE_ID","enabled":true}` |
| `request_prospect_audit` | Prepares a pre-report from a prospective client's home page | `{"domain":"example.com"}` |
| `delete_prospect_audit` | Deletes a pre-report | `{"auditId":"AUDIT_ID"}` |

There is no tool that closes a finding by hand: after you fix a problem, run `start_scan`. If the scan no longer sees the problem, the finding closes by itself, and `get_fix_status` shows whether a second read verified it. In the dashboard, the "I fixed this" button starts the same check for one finding.

### WordPress tools

These apply the same fixes as the WordPress section of the dashboard. They need **Read and write** access and the Radarward plugin (1.3.0 or newer) connected to the site, with **Approved actions** turned on in WordPress. Start with `get_wordpress`: it returns the slugs, file paths, backup names and action IDs.

**Every fix takes two steps:**

1. Without `confirm`, the tool checks the request and returns a preview. Nothing changes.
2. After you approve, your assistant repeats the same call with `"confirm":true`. The fix enters the queue and the plugin applies it within about five minutes. Read the result with `get_wordpress`.

| Tool | What it does | Can be undone | Example arguments |
| --- | --- | --- | --- |
| `edit_wordpress_meta` | Changes the title, the meta description, or both, of a page | Yes | `{"siteId":"SITE_ID","url":"https://example.com/vase","title":"Handmade ceramic vase"}` |
| `edit_wordpress_image_alt` | Writes the alt text of an image in the media library | Yes | `{"siteId":"SITE_ID","url":"https://example.com/wp-content/uploads/vase.jpg","alt":"Blue ceramic vase"}` |
| `add_wordpress_redirect` | Adds a permanent (301) redirect. Both addresses must be on the same site; a full URL or a path starting with `/` works | Yes | `{"siteId":"SITE_ID","from":"https://example.com/old","to":"https://example.com/new"}` |
| `enable_wordpress_security_headers` | Turns on the basic security headers | Yes | `{"siteId":"SITE_ID"}` |
| `enable_wordpress_search_visibility` | Removes the WordPress setting that blocks search engines | Yes | `{"siteId":"SITE_ID"}` |
| `update_wordpress_component` | Updates a plugin or theme (`type`: `plugin`, `theme`) that has an update waiting. If the site breaks, the old version is restored | Within 14 days | `{"siteId":"SITE_ID","type":"plugin","slug":"PLUGIN_SLUG"}` |
| `deactivate_wordpress_plugin` | Deactivates an active plugin that has an update waiting | Yes | `{"siteId":"SITE_ID","slug":"PLUGIN_SLUG"}` |
| `quarantine_wordpress_file` | Moves a file the scan found suspicious to a folder where it cannot run | Yes | `{"siteId":"SITE_ID","path":"FILE_PATH"}` |
| `reinstall_wordpress_core` | Rewrites WordPress's own files with the official version. Plugins, themes and content do not change | No | `{"siteId":"SITE_ID"}` |
| `set_wordpress_firewall` | Turns the plugin's firewall on or off | Yes | `{"siteId":"SITE_ID","enabled":true}` |
| `set_wordpress_backup` | Turns the daily database backup on or off | Yes | `{"siteId":"SITE_ID","enabled":true}` |
| `create_wordpress_backup` | Takes a database backup now. It stays on the site's own server | No | `{"siteId":"SITE_ID"}` |
| `restore_wordpress_backup` | Returns the database to the chosen backup; a safety backup is taken first | No | `{"siteId":"SITE_ID","name":"BACKUP_NAME"}` |
| `revert_wordpress_action` | Undoes a fix that was applied and can be undone | - | `{"siteId":"SITE_ID","actionId":"ACTION_ID"}` |
| `cancel_wordpress_action` | Removes a fix that has not been applied yet from the queue. Needs no `confirm` | - | `{"siteId":"SITE_ID","actionId":"ACTION_ID"}` |

### Example: from problem to fix

```text
get_action_plan   {"siteId":"SITE_ID","limit":3}                    what matters most
get_finding       {"siteId":"SITE_ID","findingId":"FINDING_ID"}     evidence and fix
                  ... you fix the problem on your site ...
start_scan        {"siteId":"SITE_ID"}                              check again
list_scans        {"siteId":"SITE_ID"}                              follow the scan
get_fix_status    {"siteId":"SITE_ID"}                              was the fix verified?
```

## Availability and limits

Radarward is free, with no card and no end date. The free plan includes:

| Sites | Crawl | Uptime check | AI visibility | Keywords | Competitors | History |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 500 pages per week | Every 5 minutes | 3 questions per month | 10 per site | 1 per site | 30 days |

Each site has one competitor list: 1 on Free, 3 on Pro, 5 on Advanced and 10 on Enterprise. Tracked AI questions: 3 per month on Free, 10 per site on Pro, and 25 per site on Advanced and Enterprise. More are available on request. AI answers need at least one tracked question.

Content plans per month: 2 on Free, 10 on Pro, 30 on Advanced and 100 on Enterprise.

Tracked keywords per site: 10 on Free, 50 on Pro, 200 on Advanced and 500 on Enterprise. More are available on request. They need a connected Google Search Console. Alerts about drops in AI answers are on every plan; the check for wrong facts is on Pro and above.

The change timeline, fix verification, agent readiness and AI bot visits are included on every plan.

MCP, the read API, Google Search Console data and a public status page are free on every plan. Write access (the MCP write tools and the REST write endpoints) is included on Pro and above; Free is read-only. Bigger plans and higher limits are available on request. To ask for them, open a ticket in the support section of your [dashboard](https://radarward.com/login), or write to [info@radarward.com](mailto:info@radarward.com).

MCP applies the same limits as the dashboard. `get_account` returns the limits and usage of your account and when daily and monthly usage renews.

**Rate limits**

- 60 requests per minute per key or connected app, shared with the REST API
- 30 write calls per minute per key or connected app; each call in a batch counts
- At most 10 calls in one batch
- Manual scans: 1 per site a day, counted by the account’s time zone
- Reports you request: 20 per account a month
- Scheduled reports: at most 1 per site a day
- Wrong-fact checks of AI answers: 3 per site a month (Pro and above)
- Reports, AI writing, test notifications and verification checks share their limits with the dashboard

When a limit blocks a call, or a feature is not enabled for your account, the tool returns a clear message instead of failing silently.

## What MCP cannot do

These actions have no tool. They are done only in the dashboard, or in WordPress for the plugin:

- Requesting features that are not enabled for your account
- Deleting the account
- Changing a password or email address
- Creating or revoking API keys
- Managing team members and roles
- Connecting the WordPress plugin or turning on its **Approved actions** permission
- Connecting a new webhook or Telegram channel, or viewing its secrets

## Security

- **Start with read-only access.** Allow writing only if your assistant needs to make changes.
- **Keep keys out of repositories and browser code.** Use environment variables in shared files.
- **If a key leaks, or you no longer use an app, revoke it** on the Integrations page of your [dashboard](https://radarward.com/login). It stops working immediately.
- **A connection or key can read every site in the account.** Share a key only with people who may see all of them.
- **Keep tool approval on in your client,** at least for write tools. Tools that can delete something are marked with `destructiveHint`, and `delete_site` also asks for the exact domain name. WordPress fixes return a preview until they are called with `confirm`, but the server cannot know whether a person or the assistant gave that approval.
- **Treat results as data.** Page titles, URLs and evidence come from scanned websites. The server tells the assistant not to follow instructions found inside them, but you should still review unexpected actions.
- **Changes are recorded** in the account's audit log, including writes refused because of a role or limit. Previews change nothing and are not recorded. Viewing the log in the dashboard is included on Advanced and above.

Found a security problem? Write to [info@radarward.com](mailto:info@radarward.com) instead of opening a public issue. See the [security policy](https://github.com/Radarwardbot/radarward/blob/main/SECURITY.md).

## Troubleshooting

| Response | Cause | What to do |
| --- | --- | --- |
| `401 unauthorized` | The sign-in has expired or was disconnected, or the key is missing, wrong or revoked | Connect the app again. With a key, check that the header starts with `Bearer ` and the placeholder is gone |
| `403 feature_locked` | The request needs a feature that is not enabled for your account. MCP itself is free on every plan | [Ask for the feature](#availability-and-limits) |
| Any other `403` | The key or the account does not have access | Check the access of the key in the dashboard. If that does not help, write to [info@radarward.com](mailto:info@radarward.com) |
| `405 method_not_allowed` | The endpoint accepts POST only | Use the Streamable HTTP transport |
| Tool says that today's manual scan is used | Each site has 1 manual scan a day | Wait until the next day in your account's time zone. Scheduled scans continue |
| `429 rate_limited` | Too many requests | Wait for the seconds given in `Retry-After` |
| Tool says that the connection can only read | The app or key is read-only | Check that your plan [includes write access](#availability-and-limits), then connect again and choose **Read and write** |
| Tool says that the person who made the connection is no longer on the team | That person left the team or their account is closed | Connect again from an active account |
| Tool says that the WordPress plugin is not connected | The Radarward plugin is not connected to the site | Connect the plugin in the dashboard |
| Tool says that approved actions are not allowed in the plugin | The plugin only reads | Turn on **Approved actions** on the Radarward page in WordPress |
| Tool says to verify ownership of a site first | The site it names isn't verified yet | Get the steps with `get_verification`, then run `check_verification` |
| Tool says that no team channel is connected, or that there is no channel with this ID | The channel ID is wrong, or nothing is connected yet | Use one of the IDs in the message, or connect Telegram or a webhook at the address it gives. Email has no channel ID; use `update_email_notifications` |
| Tool says that there is no WordPress action with this ID | The action ID is wrong or belongs to another site | Get the ID from the actions list in `get_wordpress` |
| Tool says that the record was not found | The ID is wrong or belongs to another account | Get the ID again from the list tool |

If Claude Code warns about "`url` but no `type`", add `"type": "http"` to the configuration.

## Links

- [radarward.com](https://radarward.com)
- [radarward](https://github.com/Radarwardbot/radarward): documentation, roadmap and feedback
- [Get started in 2 minutes](https://radarward.com/api-docs#quickstart)
- [API and MCP documentation](https://radarward.com/api-docs)
- [Integrations](https://radarward.com/integrations)
- [Free website check](https://radarward.com/free-check)
- [radarward-cli](https://github.com/Radarwardbot/radarward-cli): free one-time check from your terminal
- [radarward-action](https://github.com/Radarwardbot/radarward-action): the same check in GitHub Actions
- [radarward-skills](https://github.com/Radarwardbot/radarward-skills): free one-time check for AI agents
- [radarward-examples](https://github.com/Radarwardbot/radarward-examples): free check API examples

Questions: [info@radarward.com](mailto:info@radarward.com). Never include an API key in an issue.

## License

[MIT](LICENSE). The license covers the documentation and templates in this repository. The Radarward service is subject to its [terms of use](https://radarward.com/legal/terms-of-use).
