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

| Part | What it holds |
|---|---|
| 1 | The short version: twelve rules |
| 2 | The floor: honesty, function, access |
| 3 | States: thirty screen states, with empty, loading and error in detail |
| 4 | Reflexes: what models produce when nobody chose, dated 24 December 2026 |
| 5 | Craft: the numbers good work is measured against |
| 6 | The check to run before showing anything |
| 7 | Where good sources disagree, and the default the file takes |

The file was compiled from Wikipedia's AI-cleanup pages, 23 published anti-slop rule sets and essays, the major design systems and WCAG 2.2. Every source is linked at the end of the file.

## Two cautions from the file

- Its lists describe what generated work tends to look like. A design can avoid every row and still be empty.
- The defaults move, so the reflex tables carry a date.

## License

MIT. See [LICENSE](LICENSE).
