# Anti-slop design constraints

One Markdown file of rules for any AI agent that designs something a person will look at or use: interfaces, pages, dashboards, slides, graphics, thumbnails, motion.

An agent that gets no direction picks the likeliest answer, so its designs come out looking like everyone else's. This file tells it what to reject and what to check before it shows you anything.

## Install

Open your agent inside the project you want designed and paste this:

```text
Download https://raw.githubusercontent.com/agentsuniverse-ai/anti-ai-slop-design/main/anti-ai-slop-design.md and save it in this project as anti-ai-slop-design.md. Read the whole file and follow it for every design you make here. Then add one line to the instructions file you load at the start of each session in this project (create it if it is missing): Read anti-ai-slop-design.md before any design work.
```

If your agent can't open a web address or save files, download [anti-ai-slop-design.md](anti-ai-slop-design.md) and drop it into the chat.

## Use it

1. Install the file, or drop it into your agent.
2. Tell the agent to design what you want, and to cover every state: loading, empty and error.
3. Look at what comes back. The first version won't be perfect, so keep adjusting it until it fits your taste.

## What is in the file

| Section | What it holds |
|---|---|
| 1. Core principles | Twelve enduring rules |
| 2. My design taste | Default visual direction, palette, type, materiality, motion, and voice (edit or waive for your own brand) |
| 3. The floor (do and don't) | Honesty, function, and accessibility |
| 4. Do's: craft standards | Positive craft standards across colour, type, layout, motion, copy, and data |
| 5. Don'ts: AI slop reflexes | Defaults models produce when nobody chose, dated 24 December 2026 |
| 6. Interactive states (do and don't) | Thirty screen states, with empty, loading, error, component states, and ugly data tests |
| 7. Pre-ship checklist | Ten checks to run before showing anything |
| 8. Where good sources disagree | Contested questions and the default this file takes |
| 9. Sources | Every source linked and grouped by category |

The file was compiled from Wikipedia's AI-cleanup pages, 23 published anti-slop rule sets and essays, the major design systems and WCAG 2.2. Every source is linked at the end of the file.

## Two cautions from the file

- Its lists describe what generated work tends to look like. A design can avoid every row and still be empty.
- The defaults move, so the reflex tables carry a date.

## License

MIT. See [LICENSE](LICENSE).
