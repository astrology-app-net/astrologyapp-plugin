# AstrologyApp for Claude

Ask Claude about your day, your year or your relationships, and get answers worked out from your real birth chart. AstrologyApp calculates the positions (tropical zodiac, Placidus houses, aspects with orbs). Claude does the reading, in your language.

## What you can ask

- "Use AstrologyApp to tell me how today's sky touches my chart."
- "Which days next month are best for signing a contract, according to my chart?"
- "What does my solar return say about this year?"
- "Create a birth chart for me: 10 March 1992, 14:20, Lisbon, Portugal."

## What is inside

- **astrologer** skill: which calculations to use for each question, and how to explain them in plain words.
- **get-started** skill: checks which charts are connected, or helps you create your first one.
- **AstrologyApp connector** (`https://www.astrologyapp.net/mcp`): the calculations. The plugin runs no code on your computer.

## Getting started

1. Install the plugin.
2. Connect AstrologyApp: under Connectors on the plugin's page, or with `/mcp` in Claude Code.
3. Sign in to AstrologyApp, or create a free account there.
4. Ask Claude: "Get me started with AstrologyApp."

## What needs the Full Map

With any account you can create charts and see their Sun, Moon and Ascendant. Everything else works on charts that have the Full Map, which is bought once per chart on AstrologyApp. Nothing can be bought through this plugin.

## Your data

Claude sends AstrologyApp what a question needs, such as a chart, a date or a birth city. If you ask for a new chart, that includes the name and birth details, which are saved in your AstrologyApp account. AstrologyApp does not receive your conversation. You can disconnect at any time in Claude, or in your AstrologyApp account under Connected apps. See the [privacy policy](https://www.astrologyapp.net/en/privacy-policy).

Astrology is for reflection and entertainment. It is not medical, legal or financial advice.

## If something does not work

- **Claude does not use AstrologyApp:** check that the connector is connected, then name it in your question: "Use AstrologyApp to...".
- **Claude asks you to sign in again:** disconnect AstrologyApp, connect it once more and sign in.
- **A chart shows only three signs:** it does not have the Full Map yet.

## Help

support@astrologyapp.net
