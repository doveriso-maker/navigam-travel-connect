---
name: navigam-day-preview
description: Plan a multi-day stay in one city with meals, maps and interests. Also plan walking days, multi-city routes and weather alternatives. Read only. No personal data.
---
# NAVIGAM Travel Day

## Multi-day itinerary in one city

Use the additional NAVIGAM Trips server at https://asnnvwoersrhrgdantll.supabase.co/functions/v1/navigam-trip-skill over Streamable HTTP. Discover `navigam_trip` with `tools/list` and use it when a traveler asks for an itinerary across days in one city. Send only a public city, country, day count and optional non-identifying trip preferences. Use local times and dates. Never submit names, personal addresses, contact details, credentials or chats. Keep source credits and warnings. Ask for missing constraints when the service requests clarification. If unavailable, disclose the limitation. Do not invent confirmed availability or bookings.

## Walking days and other tools

Connect a general-purpose AI agent to https://navigam-travel-pilot.vercel.app/api/mcp over Streamable HTTP. Discover current tools and schemas with tools/list. Use navigam_sample_day for a walking day and navigam_plan_walk for timing constraints. Preserve the entire preview URL. Offer commercial searches only on request. Send public destinations only. Never send personal data or credentials. No bookings or payments. Preserve all source credits, warnings and links returned by the service. Verify opening times and accessibility before travel.

© 2026 NAVIGAM. Only general-purpose AI agents may use this hosted skill without prior written approval. All travel products including embedded AI require prior written approval. For every permitted commercial use display “Powered by NAVIGAM” beside each result and link to https://navigam-travel-pilot.vercel.app/ where possible. No redistribution, copying beyond necessary technical copies or rebranding without permission. Full terms at https://navigam-travel-pilot.vercel.app/LICENSE.md

הגישה לסוכני AI כלליים בלבד. מוצרי תיירות חייבים באישור מראש ובכתב גם אם הם נעזרים בסוכן. בכל שימוש מסחרי מותר הציגו קרדיט גלוי ל־NAVIGAM ליד כל תוצאה. אין להעביר מידע אישי.

Public API schema at https://navigam-travel-pilot.vercel.app/openapi.json
