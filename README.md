# Diario Migrante

A daily immigration newspaper in plain Spanish. Live at [diariomigrante.com](https://diariomigrante.com).

*Periódico diario de noticias de inmigración en español claro.*

One edition every morning, five stories each, free and with no sign-up. An AI agent researches the day's immigration news, writes each story in Spanish, draws its picture and sends the edition by email. Every story links to its original sources.

## What's in the paper

| Section | What it is |
|---|---|
| Portada | Today's edition |
| Ediciones | Every past edition |
| El calendario | Dates that matter, each tied to a story, with a calendar feed |
| Las herramientas | Reference pages: processing times, the visa bulletin, fees and TPS |
| El registro | Everything that came in today, with its time and source |

## How an edition is made

1. Each morning an agent researches the news and writes five stories in Spanish.
2. The site draws a picture for each story.
3. The edition goes on the front page and out by email to subscribers.

A second agent refreshes the reference pages once a week.

## Run it

```bash
wrangler dev       # run it on your machine
wrangler deploy    # ship it to diariomigrante.com
```

It's a Cloudflare Worker with a D1 database and R2 for the drawings. Plain HTML, CSS and JavaScript, no framework.

## Where things live

| Folder | What's in it |
|---|---|
| `src/` | The Worker: the pages, the open API, the calendar, the reference pages and the MCP server |
| `public/` | The stylesheet, page scripts and the masthead |
| `docs/routines/` | The instructions the daily and weekly agents follow |
| `scripts/` | Drawing tests and backfills |
| `design/` | Design explorations |

## For AI agents

The paper is open to agents. [`/llms.txt`](https://diariomigrante.com/llms.txt) is the guide, every edition and story has a Markdown twin, and there's an MCP server at `https://diariomigrante.com/mcp`.
