---
name: get-started
description: First steps with AstrologyApp. Checks which birth charts are connected, helps create the first one and shows what can be asked. Use when the user has just installed AstrologyApp, or asks how to start or what it can do.
---

# Get started with AstrologyApp

1. Call `list_charts`. If the AstrologyApp tools are not available or need a sign-in, explain that the AstrologyApp connector has to be connected first: under Connectors on the plugin's page, or with `/mcp` in Claude Code. Someone without an account can create a free one on the page that opens. Never ask for a password in the chat.
2. If `charts` has charts, greet the user by the label of the chart marked `is_self_chart` and give its Sun, Moon and Ascendant in one line.
3. If `charts` is empty and `charts_not_connected` has charts, those do not have the Full Map yet. Give a short reading of their Sun, Moon and Ascendant only. If the user wants something that needs more, say which part of the result's `full_map` covers it and share that chart's `chart_url`.
4. If the account has no chart, offer to create one here. Ask for the birth date, the birth time if known, and the birth city, then use `search_birth_city` and `create_chart`. Give a short reading of the Sun, Moon and Ascendant it returns, and say in one sentence that the rest of the chart comes with its Full Map, with the link from the result.
5. Suggest three things to ask: how today's sky touches their chart, what the week looks like for work or love, and the best days this month for a plan. If no chart has the Full Map, say that these need it.
6. Keep it short, in prose, in the user's language. Do not quote a price for the Full Map: it is on the linked page.
