# NAVIGAM Trips

Plan a stay in one city with daily stops, meals and map links. You can start with a public destination and the number of days, or with travel decisions from a group.

## Connect once

In a client that supports a remote MCP server over Streamable HTTP, add **NAVIGAM Trips** using this URL.

`https://asnnvwoersrhrgdantll.supabase.co/functions/v1/navigam-trip-skill`

No NAVIGAM sign-in or API key is required. Approve the tools you want in your client. The two Trips tools are `navigam_trip` and `navigam_whatsapp_import`. If you only see walking-day tools, you have the separate Travel Day connection. Keep it if you use it. Add Trips to plan a multi-day stay. Availability depends on your client and account. [Setup examples](README.md#install-from-github) · [Privacy and data handling](SECURITY.md)

## Try it in your own words

- “Plan three relaxed days in Vienna, Austria for two adults. Include local food, parks and maps.”
- “Our group agreed on four days in Rome, Italy. Some want museums and others prefer nature. Help us decide what to include before planning.”
- ״תכנן למשפחה ארבעה ימים בלונדון בקצב רגוע, עם טבע, ארוחות וקישורי מפה.״

Use public places only. Share group decisions only when authorized. Keep WhatsApp files on your device. Provide an anonymous summary without names, direct quotes, contact details or private addresses. Confirm the summary before planning. The tool does not read a live chat or post to a group.

Check opening times, holiday schedules, travel times, prices and access before leaving. No booking or payment is made. Some Viator links may earn NAVIGAM a commission. Keep source credits and any warnings with the itinerary.

## חיבור ותכנון בעברית

בחיבור שתומך ב־MCP מרוחק מוסיפים את הכתובת שלמעלה ובוחרים את כלי התכנון. מתחילים בעיר, במדינה ובמספר הימים. אפשר להוסיף תאריכים, הרכב נוסעים, קצב ותחומי עניין. בקבוצה משתפים רק סיכום אנונימי מוסכם, בודקים את ההחלטות ומאשרים אותן לפני התכנון. קובץ השיחה נשאר אצלכם.

## Optional walking-day connection

Connect a general-purpose AI agent to https://navigam-travel-pilot.vercel.app/api/mcp over Streamable HTTP. Discover current tools and schemas with tools/list. Use navigam_sample_day for a walking day and navigam_plan_walk for timing constraints. Preserve the entire preview URL. Offer commercial searches only on request. Send public destinations only. Never send personal data or credentials. No bookings or payments. Preserve all source credits, warnings and links returned by the service. Verify opening times and accessibility before travel.

© 2026 NAVIGAM. Only general-purpose AI agents may use this hosted skill without prior written approval. All travel products including embedded AI require prior written approval. For every permitted commercial use display “Powered by NAVIGAM” beside each result and link to https://navigam-travel-pilot.vercel.app/ where possible. No redistribution, copying beyond necessary technical copies or rebranding without permission. Full terms at https://navigam-travel-pilot.vercel.app/LICENSE.md

הגישה לסוכני AI כלליים בלבד. מוצרי תיירות חייבים באישור מראש ובכתב גם אם הם נעזרים בסוכן. בכל שימוש מסחרי מותר הציגו קרדיט גלוי ל־NAVIGAM ליד כל תוצאה. אין להעביר מידע אישי.

Public API schema at https://navigam-travel-pilot.vercel.app/openapi.json
