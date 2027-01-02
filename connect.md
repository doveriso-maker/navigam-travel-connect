# NAVIGAM Trips

**Turn group decisions into a trip you can keep using.** Plan 1–31 days in one city with arrival and departure times, meal breaks and maps. If plans change, use the same day's stops to review transfers, compare indoor alternatives or count anonymous votes.

[Connect your agent · חיבור לפי סוכן](INSTALL.md) · [Install in Cursor](https://cursor.com/install-mcp?name=navigam&config=eyJ1cmwiOiJodHRwczovL25hdmlnYW0tdHJhdmVsLXBpbG90LnZlcmNlbC5hcHAvYXBpL21jcD9hZ2VudD1jdXJzb3IifQ%3D%3D) · [VS Code](examples/copilot.json) · [Gemini CLI](INSTALL.md#gemini-cli) · [Codex](INSTALL.md#codex-cli)

**מההחלטות בקבוצה למסלול שאפשר להמשיך לעבוד איתו.** אפשר להתחיל מסיכום אנונימי מאושר או ישירות מעיר ומספר ימים. אם צפוי גשם ביום השני, בודקים חלופות לפי התחנות שכבר נבחרו. שעות ומחירים הם הצעות, ויש לבדוק אותם מול המקור.

## Connect once

Use one Streamable HTTP connection for the full set of tools.

`https://navigam-travel-pilot.vercel.app/api/mcp`

No NAVIGAM account or API key is required. Choose which tools to allow. Check `tools/list` for `navigam_trip` and `navigam_whatsapp_import`. If the list is out of date, refresh discovery in your client before adding another connection. The standalone Trips endpoint offers just two tools and may not include links for day follow-ups. If your client lists both servers, choose the full connection for the itinerary and avoid duplicate calls.

[Setup examples](README.md#install-from-github) · [Privacy and data handling](SECURITY.md)

## Try it in your own words

- “Plan three relaxed days in Vienna, Austria for two adults. Include local food, parks and maps.”
- “Our group agreed on four days in Rome, Italy. Some want museums and others prefer nature. Help us decide what to include before planning.”
- ״תכנן למשפחה ארבעה ימים בלונדון בקצב רגוע, עם טבע, ארוחות וקישורי מפה.״

Use public places only. Share group decisions only when authorized. Keep WhatsApp files on your device. Provide an anonymous summary without names, direct quotes, contact details or private addresses. Confirm the summary before planning. The tool does not read a live chat or post to a group.

Check opening times, holiday schedules, travel times, prices and access before leaving. No booking or payment is made. Some Viator links may earn NAVIGAM a commission. Keep source credits and any warnings with the itinerary.

## חיבור ותכנון בעברית

בחיבור שתומך ב־MCP מרוחק מוסיפים את הכתובת שלמעלה ובוחרים את כלי התכנון. מתחילים בעיר, במדינה ובמספר הימים. אפשר להוסיף תאריכים, הרכב נוסעים, קצב ותחומי עניין. בקבוצה משתפים רק סיכום אנונימי מוסכם, בודקים את ההחלטות ומאשרים אותן לפני התכנון. קובץ השיחה נשאר אצלכם.

## Walking days on the same connection

Connect a general-purpose AI agent to https://navigam-travel-pilot.vercel.app/api/mcp over Streamable HTTP. Discover current tools and schemas with tools/list. Use navigam_sample_day for a walking day and navigam_plan_walk for timing constraints. Preserve the entire preview URL. Offer commercial searches only on request. Send public destinations only. Never send personal data or credentials. No bookings or payments. Preserve all source credits, warnings and links returned by the service. Verify opening times and accessibility before travel.

© 2026 NAVIGAM. Only general-purpose AI agents may use this hosted skill without prior written approval. All travel products including embedded AI require prior written approval. For every permitted commercial use display “Powered by NAVIGAM” beside each result and link to https://navigam-travel-pilot.vercel.app/ where possible. No redistribution, copying beyond necessary technical copies or rebranding without permission. Full terms at https://navigam-travel-pilot.vercel.app/LICENSE.md

הגישה לסוכני AI כלליים בלבד. מוצרי תיירות חייבים באישור מראש ובכתב גם אם הם נעזרים בסוכן. בכל שימוש מסחרי מותר הציגו קרדיט גלוי ל־NAVIGAM ליד כל תוצאה. אין להעביר מידע אישי.

Public API schema at https://navigam-travel-pilot.vercel.app/openapi.json
