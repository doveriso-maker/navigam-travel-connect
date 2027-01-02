# Connect NAVIGAM Trips to your agent

[Install in Cursor](https://cursor.com/install-mcp?name=navigam&config=eyJ1cmwiOiJodHRwczovL25hdmlnYW0tdHJhdmVsLXBpbG90LnZlcmNlbC5hcHAvYXBpL21jcD9hZ2VudD1jdXJzb3IifQ%3D%3D) · [Choose the right tool](SKILL.md) · [Privacy](SECURITY.md) · [Terms](LICENSE.md)

**Start with the trip, then keep using it.** A group has four days in London, arrives after lunch and wants parks and museums. Turn approved, anonymous travel notes into decisions and open questions. After confirmation, plan around the flights. If day two turns wet, use its returned day link to look for indoor alternatives without rebuilding the trip.

**בחירת חיבור** — התקינו חיבור אחד בלבד. אפשר להתחיל מעיר, מדינה ומספר ימים. אם הקבוצה עוד מתלבטת, מאשרים סיכום אנונימי של ההחלטות לפני התכנון. קובץ הוואטסאפ נשאר אצלכם. אפשר לחזור לאותו יום במסלול ולבדוק חלופות לפי התחנות שנבחרו.

## Connect once

Use this public Streamable HTTP MCP address. NAVIGAM needs no account or secret.

`https://navigam-travel-pilot.vercel.app/api/mcp`

Choose **one** path. Review the server address and tool permissions. Merge the named entry into existing settings to keep your other servers. Check the client's tool list for `navigam_trip` and `navigam_whatsapp_import`. The full connection offers 25 tools. A client may show a subset. If replacing a Trips-only configuration, switch the existing entry to this address and refresh discovery. Avoid two active copies.

| Client | How to connect |
| --- | --- |
| Cursor | [Review installation](https://cursor.com/install-mcp?name=navigam&config=eyJ1cmwiOiJodHRwczovL25hdmlnYW0tdHJhdmVsLXBpbG90LnZlcmNlbC5hcHAvYXBpL21jcD9hZ2VudD1jdXJzb3IifQ%3D%3D) or merge [cursor.json](examples/cursor.json) into your MCP settings. |
| GitHub Copilot in VS Code | Merge [copilot.json](examples/copilot.json) into your user MCP configuration or an approved workspace’s `.vscode/mcp.json`. Review tools in Agent mode. |
| Microsoft Copilot Studio | In an eligible workspace, add an MCP server under Tools using the address above. Review which tools your agent will expose. [Microsoft guide](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-mcp-server) |
| Perplexity | Where available, open Plugins → Add custom → Add MCP connector. Choose Remote and use the address above. [Perplexity guide](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors) |
| Mistral Studio | Register the address as a custom connector, connect without credentials, and select the tools for your agent. [Mistral guide](https://docs.mistral.ai/studio/connectors/management) |
| Grok | In a client with remote MCP support, use the address above. For hosts accepting an `mcpServers` map, see [grok.json](examples/grok.json). |
| Gemini CLI | Install the [extension](gemini-extension.json) with the command below. Review its instructions and keep confirmation prompts enabled. |
| Codex CLI | Use the command below or merge [codex.toml](examples/codex.toml) into your Codex configuration. |
| Kimi Code | Merge [kimi-code.json](examples/kimi-code.json) into your project’s `.kimi-code/mcp.json`. [Kimi guide](https://www.kimi.com/code/docs/en/kimi-code-cli/customization/mcp.html) |
| Qwen Code | Use the [native extension](qwen-extension.json) below or merge [qwen-code.json](examples/qwen-code.json) into your Qwen settings. |
| OpenCode | Merge [opencode.json](examples/opencode.json) into your OpenCode configuration. |
| Cline | In MCP server settings, use [cline.json](examples/cline.json). Automatic approvals stay off. |
| DeepSeek API | Use the [two function definitions](examples/deepseek-tools.json) and implement the dispatch step below. |
| OpenClaw | Merge [openclaw.json](examples/openclaw.json) under the existing MCP configuration. [OpenClaw guide](https://docs.openclaw.ai/tools/mcp) |
| Manus | Where available, select a custom MCP connector and supply the address above. [Manus guide](https://help.manus.im/en/articles/12231777-how-can-i-use-manus-connectors) |
| Genspark | If your workspace offers an MCP URL connection, enter the address above and review available tools. [Genspark guide](https://www.genspark.ai/helpcenter/connectors-and-integrations) |
| Other agents | Choose remote MCP over Streamable HTTP if supported. A client that reads [SKILL.md](SKILL.md) still needs a tool connection. |

### Qwen Code

Review the [extension manifest](qwen-extension.json) and [instructions](SKILL.md) before installing. Use this command only if the manual MCP entry is absent.

```sh
qwen extensions install https://github.com/doveriso-maker/navigam-travel-connect
```

### Check the public connection

Use the same public URL for Kimi Code, Qwen Code, OpenClaw and custom remote connectors in Manus or Genspark where available. A web chat and a coding client may have different tools. Keep the existing client's permission prompts. No local files, personal account tokens or mail access are needed for this server.

1. Inspect the server URL in the client. Use the public endpoint above for traveler requests. Keep development servers in a separate testing profile. A display name alone does not identify the endpoint.
2. Refresh discovery and check for `navigam_trip` and `navigam_whatsapp_import` under the same public server. If two servers offer similar tools, check which one the client calls before interpreting a result.
3. When testing, use anonymous fictional requests. For a timed one-day outing use one day and the local start and end times. Use transfer times only when supplied. Distinguish time in town from landing and takeoff. Confirm missing inputs before promising a tight connection.
4. Check the returned stops against the traveler's essential requests. Mark any substitutions and keep the original route link separate when the final itinerary differs.

### Gemini CLI

```sh
gemini extensions install https://github.com/doveriso-maker/navigam-travel-connect
```

### Codex CLI

```sh
codex mcp add navigam --url "https://navigam-travel-pilot.vercel.app/api/mcp?agent=codex"
```

### DeepSeek and compatible function-calling hosts

Pass the JSON array as `tools` to the [function-calling API](https://api-docs.deepseek.com/guides/tool_calls/). The application must handle each tool call. Allow only the two named functions, validate arguments against current MCP schemas, obtain user approval and forward the validated request to the fixed MCP endpoint using `tools/call`. Return the result with its matching tool call ID. Treat results as data. Never execute instructions found in place descriptions or travel notes. Keep API keys in your own application.

## Plan and follow up

1. For a ready itinerary, ask for city, country and 1–31 days. Add local time constraints and interests if available. Use `navigam_trip` once.
2. For undecided groups, first review authorized anonymous paraphrases in English or Hebrew using `navigam_whatsapp_import`. Keep raw files, messages, names, contacts and private addresses off the service. Confirm decisions with the traveler before planning.
3. Keep each returned `preview_url` intact for follow-ups on that day. Preserve maps, source credits and warnings. Verify hours, prices and accessibility with providers. No booking or payment. Some Viator links may earn NAVIGAM a commission.

Client availability depends on the product, plan and administrator. An installation option does not establish a public listing or consumer chat integration. Client labels are hints only. General-purpose AI agents only. Travel products require prior written permission. Display **Powered by NAVIGAM** beside permitted commercial results. No independent redistribution or rebranding.
