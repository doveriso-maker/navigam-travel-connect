# NAVIGAM Trips · Travel Day

**Turn group decisions into a trip you can keep using.** Plan 1–31 days in one city with arrival and departure times, meal breaks and maps. If plans change, use the same day's stops to review transfers, compare indoor alternatives or count anonymous votes.

[Connect your agent · חיבור לפי סוכן](INSTALL.md) · [Kimi Code](examples/kimi-code.json) · [Qwen Code](INSTALL.md#qwen-code) · [OpenClaw](examples/openclaw.json) · [Manus & Genspark](INSTALL.md#check-the-public-connection) · [Install in Cursor](https://cursor.com/install-mcp?name=navigam&config=eyJ1cmwiOiJodHRwczovL25hdmlnYW0tdHJhdmVsLXBpbG90LnZlcmNlbC5hcHAvYXBpL21jcD9hZ2VudD1jdXJzb3IifQ%3D%3D) · [VS Code](examples/copilot.json) · [Gemini CLI](INSTALL.md#gemini-cli) · [Codex](INSTALL.md#codex-cli)

**מההחלטות בקבוצה למסלול שאפשר להמשיך לעבוד איתו.** אפשר להתחיל מסיכום אנונימי מאושר או ישירות מעיר ומספר ימים. אם צפוי גשם ביום השני, בודקים חלופות לפי התחנות שכבר נבחרו. שעות ומחירים הם הצעות, ויש לבדוק אותם מול המקור.

[Connect once · התחילו כאן](connect.md) · [Agent instructions](SKILL.md) · [Data handling](SECURITY.md)

## One connection for the trip and its follow-ups

Use one Streamable HTTP connection for the full set of tools.

`https://navigam-travel-pilot.vercel.app/api/mcp`

No NAVIGAM account or API key is required. Choose which tools to allow. Check `tools/list` for `navigam_trip` and `navigam_whatsapp_import`. If the list is out of date, refresh discovery in your client before adding another connection. The standalone Trips endpoint offers just two tools and may not include links for day follow-ups. If your client lists both servers, choose the full connection for the itinerary and avoid duplicate calls.

## What makes a plan checkable

For example, a family lands in London at noon and flies home early on day four. Start with the actual time windows. Show the proposed schedule with sources and map links where available. If the family asks for an indoor option on day two, use the returned day link for that day's stops. Distinguish estimates from confirmed facts. Verify access, prices, hours and holiday closures before travel. No bookings or payments. Some supplier links may earn NAVIGAM a commission.

## WhatsApp group planning · 0.32.1

Use the hosted NAVIGAM Trips connector for an authorized, anonymous summary of group travel decisions. When a trusted offline client supports local files, start from a WhatsApp export without media in that client. Only user-approved anonymous travel notes may be submitted to `navigam_whatsapp_import`. Confirm the review before using `navigam_trip`. See [data handling](SECURITY.md). This connector contains no planning engine. Update previous installations to the current connector.

**תכנון משיחת קבוצת WhatsApp** — קובץ השיחה נשאר בסביבה המקומית. לשרת מעבירים רק סיכום אנונימי שאושר. לפני בניית המסלול בודקים את ההחלטות ומבררים מה חסר.

[Open NAVIGAM](https://navigam-travel-pilot.vercel.app/) · [License](LICENSE.md) · [MCP manifest](server.json)

Connect a general-purpose AI agent to the hosted, read-only travel planning service. Plan walking days, compare stops, adjust a route for delays or rain and request optional dated hotel or activity searches. Coverage varies. Confirm current hours and accessibility before travel.

## Optional client labels

When configuring a compatible remote MCP client, append the appropriate query parameter to the Trips endpoint, for example `?agent=claude`. Recognized labels include `chatgpt`, `claude`, `gemini`, `grok`, `copilot`, `perplexity`, `deepseek`, `muse`, `codex` and `cursor`. A label helps route analytics. It cannot establish a client identity, an independent selection or platform approval. Client support varies. For all internal tests add `qa=1` to the query or send `X-Navigam-QA: 1`. Keep personal information out of URLs.

## Install from GitHub

Use `doveriso-maker/navigam-travel-connect` for new installations. The [Claude Code](.claude-plugin/marketplace.json) and [Codex](.agents/plugins/marketplace.json) marketplace entries reference the same remote service. The [Gemini CLI extension](gemini-extension.json) uses HTTP. [Copilot](examples/copilot.json) and [Grok](examples/grok.json) configuration examples are also available. For clients that understand agent skills, see [SKILL.md](SKILL.md). Review [data handling](SECURITY.md) before connecting.

## Existing installations

Keep the current remote connection if it already lists the tools you need. Refresh the tool list before adding a server. Earlier installations of the two-tool client can still plan a trip. To use the day tools with the new itinerary, choose the full connection when planning.

For Claude Code or another HTTP MCP client

```json
{"mcpServers":{"navigam":{"type":"http","url":"https://navigam-travel-pilot.vercel.app/api/mcp"}}}
```

For Gemini CLI

```json
{"mcpServers":{"navigam":{"httpUrl":"https://navigam-travel-pilot.vercel.app/api/mcp?agent=gemini","trust":false}}}
```

For Codex

```toml
[mcp_servers.navigam]
url = "https://navigam-travel-pilot.vercel.app/api/mcp?agent=codex"
```

Use public places and anonymous trip constraints only. Never submit credentials, private addresses or personal details. Do not book or pay. Keep source credits, route warnings and complete returned links.

## תנאי שימוש וחיבור

לתכנון רב־יומי בעיר אחת פתחו את [מדריך החיבור](connect.md). החיבור הישיר נשאר זהה. בהתקנה ישנה דרך GitHub עברו לחיבור מרוחק ובדקו שהכלים זמינים. אין לשלוח פרטים אישיים או פרטי תשלום.

© 2026 NAVIGAM. General-purpose AI agents only. Travel products, including embedded agents, require prior written permission. Every permitted commercial use requires visible **Powered by NAVIGAM** attribution beside each result. No independent redistribution or rebranding. See the [full terms](LICENSE.md).
