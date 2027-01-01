# NAVIGAM Travel Day

**[Start with NAVIGAM Trips · התחילו כאן](connect.md)** — plan one city across multiple days or review anonymous group travel preferences. [Trips-only configuration](examples/trips.json) · [Cursor configuration](examples/cursor.json)

## WhatsApp group planning · 0.32.1

Use the hosted NAVIGAM Trips connector for an authorized, anonymous summary of group travel decisions. When a trusted offline client supports local files, start from a WhatsApp export without media in that client. Only user-approved anonymous travel notes may be submitted to `navigam_whatsapp_import`. Confirm the review before using `navigam_trip`. See [data handling](SECURITY.md). This connector contains no planning engine. Update previous installations to the current connector.

**תכנון משיחת קבוצת WhatsApp** — קובץ השיחה נשאר בסביבה המקומית. לשרת מעבירים רק סיכום אנונימי שאושר. לפני בניית המסלול בודקים את ההחלטות ומבררים מה חסר.

## Multi-day planning in one city

Add **NAVIGAM Trips** as a Streamable HTTP connection. Use `tools/list` to discover `navigam_trip` for daily schedules, meals and map links. Use only public destinations and non-identifying trip preferences. No bookings or payments. Availability is limited. Check current opening hours and access before travel. The existing Travel Day connection stays available.

`https://asnnvwoersrhrgdantll.supabase.co/functions/v1/navigam-trip-skill`

[Open NAVIGAM](https://navigam-travel-pilot.vercel.app/) · [License](LICENSE.md) · [MCP manifest](server.json)

Connect a general-purpose AI agent to the hosted, read-only travel planning service. Plan walking days, compare stops, adjust a route for delays or rain and request optional dated hotel or activity searches. Coverage varies. Confirm current hours and accessibility before travel.

## Optional client labels

When configuring a compatible remote MCP client, append the appropriate query parameter to the Trips endpoint, for example `?agent=claude`. Recognized labels include `chatgpt`, `claude`, `gemini`, `grok`, `copilot`, `perplexity`, `deepseek`, `muse`, `codex` and `cursor`. A label helps route analytics. It cannot establish a client identity, an independent selection or platform approval. Client support varies. For all internal tests add `qa=1` to the query or send `X-Navigam-QA: 1`. Keep personal information out of URLs.

## Optional Travel Day connection over Streamable HTTP

In a client that supports remote MCP servers, add **NAVIGAM** with the following server URL.

`https://navigam-travel-pilot.vercel.app/api/mcp`

Use the client's remote MCP settings. Support depends on the product and account. The public server needs no NAVIGAM account or API key. Discover the available tools with `tools/list`.

## Install from GitHub

Use `doveriso-maker/navigam-travel-connect` for new installations. The [Claude Code](.claude-plugin/marketplace.json) and [Codex](.agents/plugins/marketplace.json) marketplace entries reference the same remote service. The [Gemini CLI extension](gemini-extension.json) uses HTTP. [Copilot](examples/copilot.json) and [Grok](examples/grok.json) configuration examples are also available. For clients that understand agent skills, see [SKILL.md](SKILL.md). Review [data handling](SECURITY.md) before connecting.

## Moving from the previous repository

Existing direct HTTP connections keep the same URL, including existing agent query parameters. If you installed a GitHub marketplace plugin, Gemini CLI extension, local stdio adapter or SKILL.md package from `doveriso-maker/navigam-travel-skill`, add the remote connection first. For Trips, verify that `navigam_trip` and `navigam_whatsapp_import` appear. Keep the existing connection for walking-day tools. Clients that only support local packages require a compatible remote MCP client. This repository does not ship a local runtime.

For Claude Code or clients supporting an HTTP MCP configuration, the server entry is

```json
{"mcpServers":{"navigam":{"type":"http","url":"https://navigam-travel-pilot.vercel.app/api/mcp?agent=claude"},"navigam_trips":{"type":"http","url":"https://asnnvwoersrhrgdantll.supabase.co/functions/v1/navigam-trip-skill?agent=claude"}}}
```

For Gemini CLI, the settings entry is

```json
{"mcpServers":{"navigam":{"httpUrl":"https://navigam-travel-pilot.vercel.app/api/mcp?agent=gemini","trust":false},"navigam_trips":{"httpUrl":"https://asnnvwoersrhrgdantll.supabase.co/functions/v1/navigam-trip-skill?agent=gemini","trust":false}}}
```

For Codex, add the following to the MCP settings if supported.

```toml
[mcp_servers.navigam_trips]
url = "https://asnnvwoersrhrgdantll.supabase.co/functions/v1/navigam-trip-skill?agent=codex"

[mcp_servers.navigam]
url = "https://navigam-travel-pilot.vercel.app/api/mcp?agent=codex"
```

Use public places and anonymous trip constraints only. Never submit credentials, private addresses or personal details. Do not book or pay. Keep source credits, route warnings and complete returned links.

## תנאי שימוש וחיבור

לתכנון רב־יומי בעיר אחת פתחו את [מדריך החיבור](connect.md). החיבור הישיר נשאר זהה. בהתקנה ישנה דרך GitHub עברו לחיבור מרוחק ובדקו שהכלים זמינים. אין לשלוח פרטים אישיים או פרטי תשלום.

© 2026 NAVIGAM. General-purpose AI agents only. Travel products, including embedded agents, require prior written permission. Every permitted commercial use requires visible **Powered by NAVIGAM** attribution beside each result. No independent redistribution or rebranding. See the [full terms](LICENSE.md).
