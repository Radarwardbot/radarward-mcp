# Radarward MCP

**English** · [Türkçe](README_TR.md)

Connect Claude, Cursor and other AI assistants to [Radarward](https://radarward.com). Your assistant can read the state of your websites and, if you allow it, start scans, manage monitoring, change settings and apply the WordPress fixes you approve, within the limits of your plan.

| | |
| --- | --- |
| **Endpoint** | `https://radarward.com/api/mcp` |
| **Transport** | Streamable HTTP (POST), stateless |
| **Authentication** | `Authorization: Bearer YOUR_KEY` |
| **Access** | Read, or read and write. You choose per key |
| **Tools** | 66: 24 read, 42 write |
| **Plans** | Pro and above ([compare plans](https://radarward.com/fiyatlandirma)) |

Radarward hosts the server, so there is nothing to deploy. This repository contains documentation and client configuration only, not the source code of the service.

> The Radarward website, panel and server messages are currently in Turkish. Your assistant can answer you in any language.

**Contents:** [What is Radarward?](#what-is-radarward) · [Quick start](#quick-start) · [Client setup](#client-setup) · [Key scopes](#key-scopes) · [Tools](#tools) · [Plans and limits](#plans-and-limits) · [What MCP cannot do](#what-mcp-cannot-do) · [Security](#security) · [Troubleshooting](#troubleshooting)

## What is Radarward?

[Radarward](https://radarward.com) monitors websites around the clock. Its agent, Radarwardbot, finds problems, shows the evidence, puts them in order of importance and explains how to fix them.

- **Uptime:** outage checks with confirmation, content checks, SSL expiry, scheduled job (heartbeat) monitoring
- **Technical SEO:** indexing blocks, titles and descriptions, broken links, redirects, structured data, changes between scans
- **Security:** passive checks of HTTPS, security headers, cookies, email DNS records and known vulnerabilities
- **Speed:** mobile speed score and Core Web Vitals
- **AI search visibility:** AI crawler access, llms.txt, and whether AI answers mention your brand
- **Reports and alerts:** scheduled reports, email digests and team channels

Radarwardbot scans only sites whose ownership is verified, and it follows robots.txt.

No account yet? The free, keyless [radarward-skills](https://github.com/Radarwardbot/radarward-skills) runs a one-time check from your agent.

For a one-time, keyless check from your terminal or CI, use the open-source [radarward-check](https://github.com/Radarwardbot/radarward-check).

## Quick start

1. In the Radarward panel, open [**Entegrasyonlar** (Integrations)](https://radarward.com/panel/entegrasyonlar). You need to be an account owner or admin.
2. Create an API key. Under **Erişim** (Access), choose **Yalnızca okuma** (read only) or **Okuma ve yazma** (read and write).
3. Copy the key right away. It is shown only once.
4. Connect your client. For Claude Code:

```bash
claude mcp add --transport http radarward https://radarward.com/api/mcp --header "Authorization: Bearer YOUR_KEY"
```

Then ask:

- "Summarize the state of my sites in Radarward."
- "What should I fix first on example.com, and how?"
- "Did we have any downtime in the last 30 days? What caused it?"
- "I fixed the missing titles. Start a new scan." *(write key)*
- "Send me a report every Monday at 09:00." *(write key)*
- "Which WordPress plugins need an update? Update the first one." *(write key)*

## Client setup

Replace `YOUR_KEY` with your own key. Ready-made files are in [`examples/`](examples).

### Claude Code

Use the command above. Add `--scope user` to make it available in all your projects, and check the connection with `claude mcp get radarward`.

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

You can also add it as a custom connector in Claude's connector settings: enter the endpoint and choose "API key" with "Authorization: Bearer". Requests then come from Anthropic's servers instead of your computer. On team accounts everyone who uses the connector shares the same key, so keep that in mind before using a write key. Details: [Claude help center](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp)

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

## Key scopes

| Key | Read tools | Write tools |
| --- | --- | --- |
| **Yalnızca okuma** (read only) | Yes | No |
| **Okuma ve yazma** (read and write) | Yes | Yes |
| Any key created before write access launched on 26 December 2026 | Yes | No |

- **Existing keys stay read-only on MCP.** To write, create a new **Okuma ve yazma** key in the panel and replace the old one in your client.
- A write key acts on behalf of the person who created it, with that person's *current* role. If they leave the team or their account is closed, the key can no longer write.
- Owners and admins can use every write tool. Members cannot delete sites or change notifications.

## Tools

Get a `siteId` from `list_sites` first; the other IDs come from the matching `list_` or `get_` tool. The last column shows example arguments. Your client fills these in, so you can simply ask in plain language.

**Plan** is the lowest plan that includes the tool. "Advanced" is called **Gelişmiş** in the panel.

### Read tools

| Tool | Plan | What it returns | Example arguments |
| --- | --- | --- | --- |
| `get_account` | Pro | Your plan, limits, this month's usage and what this key may do | `{}` |
| `list_sites` | Pro | All sites in the account with state, health score and last check time | `{}` |
| `get_site_status` | Pro | Uptime state, health score, 30-day score history, open findings by severity | `{"siteId":"SITE_ID"}` |
| `get_verification` | Pro | Ownership verification status and instructions (DNS record, meta tag, file) | `{"siteId":"SITE_ID"}` |
| `list_scans` | Pro | Recent scans, whether one is running, and why the score changed | `{"siteId":"SITE_ID"}` |
| `get_action_plan` | Pro | Most important open issues in priority order, with score impact and a ready fix | `{"siteId":"SITE_ID","limit":5}` |
| `list_findings` | Pro | Findings by severity, 100 per page. Filter by `severity` and `status` (`open`, `ignored`, `fixed`) | `{"siteId":"SITE_ID","severity":"critical","status":"open"}` |
| `get_finding` | Pro | Explanation, fix, affected URLs, evidence and, if written, the site-specific guide | `{"siteId":"SITE_ID","findingId":"FINDING_ID"}` |
| `list_changes` | Pro | Changes between scans in page tags, robots.txt and the sitemap | `{"siteId":"SITE_ID"}` |
| `get_uptime_history` | Pro | Last check, 1/7/30-day uptime, recent incidents and their causes | `{"siteId":"SITE_ID"}` |
| `get_performance` | Pro | Latest speed measurement, Core Web Vitals and history | `{"siteId":"SITE_ID"}` |
| `get_security` | Pro | SSL certificate, security headers, email DNS records, known vulnerabilities, external resources | `{"siteId":"SITE_ID"}` |
| `get_ai_access` | Pro | Which AI crawlers can read the site, llms.txt status and a ready llms.txt draft | `{"siteId":"SITE_ID"}` |
| `get_ai_report` | Pro \* | A previously written AI report. `kind`: `summary`, `refresh`, `visibility`, `plan` | `{"siteId":"SITE_ID","kind":"summary"}` |
| `get_ai_visibility` | Advanced | Tracked questions, answers that mention your brand, rival ranking and sources | `{"siteId":"SITE_ID"}` |
| `list_heartbeats` | Pro | Scheduled jobs being watched: status, last ping, next expected ping | `{"siteId":"SITE_ID"}` |
| `list_competitors` | Pro | Tracked competitor pages and the changes seen on them | `{"siteId":"SITE_ID"}` |
| `get_log_analysis` | Pro | Search bot visits from the latest server log uploaded in the panel | `{"siteId":"SITE_ID"}` |
| `list_reports` | Pro | Prepared reports, newest first | `{"page":1}` |
| `get_report` | Pro | The data of one report and its panel address | `{"reportId":"REPORT_ID"}` |
| `list_report_schedules` | Pro | Report schedules and the next delivery | `{}` |
| `get_notification_settings` | Pro | Email settings, digest frequency, topics and connected team channels | `{}` |
| `get_wordpress` | Pro | Plugin connection, waiting updates, suspicious files, backups, firewall and the history of fixes | `{"siteId":"SITE_ID"}` |
| `list_prospect_audits` | Advanced | Pre-reports prepared for prospective clients; pass `auditId` to read one | `{}` |

### Write tools

These need an **Okuma ve yazma** key.

| Tool | Plan | What it does | Example arguments |
| --- | --- | --- | --- |
| `add_site` | Pro | Adds a site within your plan's site limit and returns verification instructions | `{"url":"https://example.com","name":"Example"}` |
| `delete_site` | Pro | **Permanently** deletes a site and its history. `confirmDomain` must match the domain | `{"siteId":"SITE_ID","confirmDomain":"example.com"}` |
| `check_verification` | Pro | Starts an ownership check. `method`: `dns_txt`, `meta_tag`, `file` | `{"siteId":"SITE_ID","method":"dns_txt"}` |
| `start_scan` | Pro | Starts a full scan of a verified site | `{"siteId":"SITE_ID"}` |
| `set_finding_status` | Pro | Ignores a finding (`ignored`) or reopens it (`open`) | `{"siteId":"SITE_ID","findingId":"FINDING_ID","status":"ignored"}` |
| `set_content_check` | Pro | Text that must, or must not, appear on the page during uptime checks. Empty text removes the rule | `{"siteId":"SITE_ID","expectedText":"Add to cart","forbiddenText":""}` |
| `set_status_page` | Pro | Turns the public status page on or off | `{"siteId":"SITE_ID","enabled":true}` |
| `set_site_revenue` | Pro | Monthly revenue in Turkish lira, used to estimate downtime cost. `null` clears it | `{"siteId":"SITE_ID","monthlyRevenue":250000}` |
| `set_redirect_scope` | Pro | Which redirects scans follow: `host`, `subdomains`, `registrable_domain` | `{"siteId":"SITE_ID","redirectScope":"subdomains"}` |
| `save_heartbeat` | Pro | Adds or edits a scheduled job monitor and returns its ping URL. Use `periodMinutes` or `cron`, not both | `{"siteId":"SITE_ID","name":"Nightly backup","cron":"0 3 * * *","graceMinutes":30}` |
| `delete_heartbeat` | Pro | Deletes a job monitor; its ping URL stops working | `{"siteId":"SITE_ID","heartbeatId":"HEARTBEAT_ID"}` |
| `edit_competitors` | Pro | Adds (`url`) or removes (`competitorId`) a competitor page | `{"siteId":"SITE_ID","action":"add","url":"https://competitor.example/pricing"}` |
| `request_report` | Pro | Prepares a report for the last 7 or 30 days | `{"siteId":"SITE_ID","days":30}` |
| `save_report_schedule` | Pro | Schedules reports. `period`: `daily`, `weekly`, `monthly`, `custom`; weekday 1 is Monday | `{"siteId":"SITE_ID","period":"weekly","weekdays":[1],"hour":9,"minute":0}` |
| `change_report_schedule` | Pro | Pauses, resumes or deletes a schedule (`pause`, `resume`, `delete`) | `{"scheduleId":"SCHEDULE_ID","change":"pause"}` |
| `update_email_notifications` | Pro | Email alerts, digest (`off`, `daily`, `weekly`), topics and recipients. Recipients must be team members; omitted fields stay as they are | `{"digest":"weekly","topics":["critical","outage"]}` |
| `set_channel_topics` | Pro | Which topics go to a connected webhook or Telegram channel: `critical`, `outage`, `score`, `jobs`, `tags`, `competitors` | `{"channelId":"CHANNEL_ID","topics":["critical","outage"]}` |
| `set_channel_enabled` | Pro | Turns a connected team channel on or off | `{"channelId":"CHANNEL_ID","enabled":false}` |
| `send_test_notification` | Pro | Sends a test to email, or to the given channel | `{"channelId":"CHANNEL_ID"}` |
| `create_ai_report` | Pro \* | Writes an AI report; uses the monthly AI quota. Same `kind` values as `get_ai_report` | `{"siteId":"SITE_ID","kind":"refresh"}` |
| `create_ai_guide` | Pro | Writes a site-specific fix guide for a finding; uses the monthly AI quota | `{"siteId":"SITE_ID","findingId":"FINDING_ID"}` |
| `edit_ai_questions` | Advanced | Adds (`question`) or removes (`questionId`) a tracked AI visibility question | `{"siteId":"SITE_ID","action":"add","question":"Which handmade vase shops are good?"}` |
| `edit_ai_rivals` | Advanced | Adds (`domain`, `name`) or removes (`rivalId`) a rival to compare in AI answers | `{"siteId":"SITE_ID","action":"add","domain":"competitor.example"}` |
| `run_ai_visibility` | Advanced | Asks the tracked questions now; uses the monthly AI quota | `{"siteId":"SITE_ID"}` |
| `set_ai_visibility_auto` | Advanced | Turns the weekly automatic measurement on or off | `{"siteId":"SITE_ID","enabled":true}` |
| `request_prospect_audit` | Advanced | Prepares a pre-report from a prospective client's home page | `{"domain":"example.com"}` |
| `delete_prospect_audit` | Pro | Deletes a pre-report | `{"auditId":"AUDIT_ID"}` |

\* `summary` and `refresh` are in Pro. `visibility` and `plan` need Advanced or the matching add-on.

There is no "mark as resolved" tool, because the panel has none either: after you fix a problem, run `start_scan`. If the scan no longer sees the problem, the finding closes by itself.

### WordPress tools

These apply the same fixes as the WordPress section of the panel. They need an **Okuma ve yazma** key and the Radarward plugin (1.3.0 or newer) connected to the site, with **Onaylı işlemler** (approved actions) turned on in WordPress. Start with `get_wordpress`: it returns the slugs, file paths, backup names and action IDs.

**Every fix takes two steps:**

1. Without `confirm`, the tool checks the request and returns a preview. Nothing changes.
2. After you approve, your assistant repeats the same call with `"confirm":true`. The fix enters the queue and the plugin applies it within about five minutes. Read the result with `get_wordpress`.

| Tool | Plan | What it does | Can be undone | Example arguments |
| --- | --- | --- | --- | --- |
| `edit_wordpress_meta` | Pro | Changes the title, the meta description, or both, of a page | Yes | `{"siteId":"SITE_ID","url":"https://example.com/vase","title":"Handmade ceramic vase"}` |
| `edit_wordpress_image_alt` | Pro | Writes the alt text of an image in the media library | Yes | `{"siteId":"SITE_ID","url":"https://example.com/wp-content/uploads/vase.jpg","alt":"Blue ceramic vase"}` |
| `add_wordpress_redirect` | Pro | Adds a permanent (301) redirect. Both addresses must be on the same site; a full URL or a path starting with `/` works | Yes | `{"siteId":"SITE_ID","from":"https://example.com/old","to":"https://example.com/new"}` |
| `enable_wordpress_security_headers` | Pro | Turns on the basic security headers | Yes | `{"siteId":"SITE_ID"}` |
| `enable_wordpress_search_visibility` | Pro | Removes the WordPress setting that blocks search engines | Yes | `{"siteId":"SITE_ID"}` |
| `update_wordpress_component` | Pro | Updates a plugin or theme (`type`: `plugin`, `theme`) that has an update waiting. If the site breaks, the old version is restored | Within 14 days | `{"siteId":"SITE_ID","type":"plugin","slug":"PLUGIN_SLUG"}` |
| `deactivate_wordpress_plugin` | Pro | Deactivates an active plugin that has an update waiting | Yes | `{"siteId":"SITE_ID","slug":"PLUGIN_SLUG"}` |
| `quarantine_wordpress_file` | Pro | Moves a file the scan found suspicious to a folder where it cannot run | Yes | `{"siteId":"SITE_ID","path":"FILE_PATH"}` |
| `reinstall_wordpress_core` | Pro | Rewrites WordPress's own files with the official version. Plugins, themes and content do not change | No | `{"siteId":"SITE_ID"}` |
| `set_wordpress_firewall` | Advanced \*\* | Turns the plugin's firewall on or off | Yes | `{"siteId":"SITE_ID","enabled":true}` |
| `set_wordpress_backup` | Advanced \*\* | Turns the daily database backup on or off | Yes | `{"siteId":"SITE_ID","enabled":true}` |
| `create_wordpress_backup` | Advanced \*\* | Takes a database backup now. It stays on the site's own server | No | `{"siteId":"SITE_ID"}` |
| `restore_wordpress_backup` | Advanced \*\* | Returns the database to the chosen backup; a safety backup is taken first | No | `{"siteId":"SITE_ID","name":"BACKUP_NAME"}` |
| `revert_wordpress_action` | Pro | Undoes a fix that was applied and can be undone | - | `{"siteId":"SITE_ID","actionId":"ACTION_ID"}` |
| `cancel_wordpress_action` | Pro | Removes a fix that has not been applied yet from the queue. Needs no `confirm` | - | `{"siteId":"SITE_ID","actionId":"ACTION_ID"}` |

\*\* Also opens on Pro with the "WordPress koruma paketi" (WordPress protection pack) add-on.

### Example: from problem to fix

```text
get_action_plan   {"siteId":"SITE_ID","limit":3}                    what matters most
get_finding       {"siteId":"SITE_ID","findingId":"FINDING_ID"}     evidence and fix
                  ... you fix the problem on your site ...
start_scan        {"siteId":"SITE_ID"}                              check again
list_scans        {"siteId":"SITE_ID"}                              follow the scan
```

## Plans and limits

MCP applies the same plan limits as the panel. `get_account` returns your own limits and usage.

| | Basic (Temel) | Pro | Advanced (Gelişmiş) | Enterprise |
| --- | --- | --- | --- | --- |
| **MCP** | Not included | Read and write | Read and write | Read and write |
| **Tools** | None | All tools marked Pro | All tools | All tools |
| Sites | 1 | 5 | 15 | Custom |
| Pages per scan | 500 | 5,000 | 25,000 | Custom |
| Scheduled full scan | Weekly | Daily | Daily | Daily |
| Uptime check | Every 5 minutes | Every minute | Every minute | Every minute |
| Heartbeats per site | None | 3 | 10 | Custom |
| AI visibility questions per site | None | 10 with add-on | 25 | Custom |
| AI visibility rivals per site | None | 5 with add-on | 10 | Custom |
| History | 30 days | 1 year | 2 years | Custom |

The "Ek görünürlük sorusu" (extra visibility questions) add-on adds 10 questions and 5 rivals per site to these limits. On Pro it also needs the AI visibility deep analysis add-on.

Some Advanced tools also open on Pro with an add-on: AI visibility deep analysis, AI content plan, the WordPress protection pack, or the white-label agency pack for prospect audits. The 7-day free trial uses the Basic limits, so it does not include MCP.

**Rate limits**

- 60 requests per minute per key, shared with the REST API
- 30 write calls per minute per key; each call in a batch counts
- At most 10 calls in one batch
- Manual scans: 1 per hour and 5 per day for each site
- Reports, AI writing, test notifications and verification checks share their limits with the panel

When a plan or limit blocks a call, the tool returns a clear message in Turkish instead of failing silently. For example, on Pro:

> Bu özellik Gelişmiş paketinde ve üstünde ya da “Yapay zekâ görünürlüğü derin analizi” eklentisiyle var.
>
> *(This feature is available on Advanced and above, or with the "AI visibility deep analysis" add-on.)*

See [plans](https://radarward.com/fiyatlandirma) for current details.

## What MCP cannot do

These actions have no tool. They are done only in the panel, or in WordPress for the plugin:

- Payments and invoices
- Buying, upgrading or canceling a plan or add-on
- Deleting the account
- Changing a password or email address
- Creating or revoking API keys
- Managing team members and roles
- Connecting the WordPress plugin or turning on its **Onaylı işlemler** permission
- Connecting a new webhook or Telegram channel, or viewing its secrets

## Security

- **Start with a read-only key.** Create a write key only if your assistant needs to make changes.
- **Keep keys out of repositories and browser code.** Use environment variables in shared files.
- **If a key leaks, revoke it** on the [Integrations page](https://radarward.com/panel/entegrasyonlar). It stops working immediately.
- **A key can read every site in the account.** Share it only with people who may see all of them.
- **Keep tool approval on in your client,** at least for write tools. Tools that can delete something are marked with `destructiveHint`, and `delete_site` also asks for the exact domain name. WordPress fixes return a preview until they are called with `confirm`, but the server cannot know whether a person or the assistant gave that approval.
- **Treat results as data.** Page titles, URLs and evidence come from scanned websites. The server tells the assistant not to follow instructions found inside them, but you should still review unexpected actions.
- **Changes are recorded** in the account's audit log, including writes refused because of a role or plan. Previews change nothing and are not recorded. Viewing the log in the panel requires Enterprise or the audit log add-on.

Found a security problem? Write to [info@radarward.com](mailto:info@radarward.com) instead of opening a public issue.

## Troubleshooting

| Response | Cause | What to do |
| --- | --- | --- |
| `401 unauthorized` | The key is missing, wrong or revoked | Check that the header starts with `Bearer ` and the placeholder is gone |
| `403 feature_locked` | Your plan does not include MCP | [Compare plans](https://radarward.com/fiyatlandirma) |
| `403 subscription_inactive` | The subscription is not active | Check your subscription in the panel |
| `405 method_not_allowed` | The endpoint accepts POST only | Use the Streamable HTTP transport |
| `429 rate_limited` | Too many requests | Wait for the seconds given in `Retry-After` |
| Tool says "Bu anahtar yalnızca okur" | The key is read-only | Create an **Okuma ve yazma** key |
| Tool says "Anahtarı oluşturan kişi artık ekipte değil" | That person left the team or their account is closed | Create a new key from an active account |
| Tool says "WordPress eklentisi bağlı değil" | The Radarward plugin is not connected to the site | Connect the plugin in the panel |
| Tool says "Eklentide onaylı işlemlere izin verilmemiş" | The plugin only reads | Turn on **Onaylı işlemler** on the Radarward page in WordPress |
| Tool says "Kayıt bulunamadı" | The ID is wrong or belongs to another account | Get the ID again from the list tool |

If Claude Code warns about "`url` but no `type`", add `"type": "http"` to the configuration.

## Links

- [radarward.com](https://radarward.com)
- [API and MCP documentation](https://radarward.com/api-belgesi) (Turkish)
- [Integrations](https://radarward.com/entegrasyonlar)
- [Plans](https://radarward.com/fiyatlandirma)
- [Free website check](https://radarward.com/ucretsiz-kontrol)
- [radarward-skills](https://github.com/Radarwardbot/radarward-skills): free one-time check for AI agents
- [radarward-examples](https://github.com/Radarwardbot/radarward-examples): free check API examples

Questions: [info@radarward.com](mailto:info@radarward.com). Never include an API key in an issue.

## License

[MIT](LICENSE). The license covers the documentation and templates in this repository. The Radarward service is subject to its [terms of use](https://radarward.com/yasal/kullanim-kosullari).
