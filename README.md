# Saley: an AI sales chief of staff

Saley helps a small sales team know who to contact next and why. I designed and built it at [membrane.social](https://membrane.social), where I work as the Founding AI GTM Engineer.

This repo is a case study. The production code is private.

![Saley dashboard: the outreach funnel](docs/dashboard.png)

<sub>Names, companies and emails are blurred in every screenshot.</sub>

## The problem

- About 1,900 leads sat in one Google Sheet.
- The team could not see account news, leads that were waiting, or goals that were blocked.
- Good leads went cold because nobody saw the signal in time.

## What Saley does

- **Reads 94 signal sources** (news feeds, APIs, research papers) and scores each story with Claude. It keeps only what matters to an account.
- **Syncs both ways** between the Google Sheet and PostgreSQL, so the team keeps working in the sheet they know.
- **Suggests who to contact next**, ranked by fit score.
- **Finds people with Apollo**, with a human approving each credit before it is spent.
- **Drafts emails and LinkedIn messages** for review.
- **Answers the team's questions** through a Claude agent in Discord and on the dashboard, checked by an eval set.
- **Routes work by owner** and runs a health monitor that turns the top bar red when a job fails.

## Results (snapshot, 25 Nov 2026)

| What | Number |
| --- | --- |
| News items scored | 1,524 |
| News items kept | 24 |
| Sheet rows synced | 1,913 (0 missing) |
| API calls | 2,925 (0 errors) |
| Automated tests | 3,200+ |

**Outreach funnel (30 Nov 2026, as in the screenshot above):** 1,931 people → 484 contacted → 264 connected → 104 in a conversation → 9 meetings.

## How it works

```mermaid
flowchart LR
  subgraph IN["Outside data"]
    SH["Google Sheet"]
    AP["Apollo"]
    NEWS["94 signal sources"]
    MAIL["Team mailbox"]
  end
  subgraph SRV["Server (Docker Compose)"]
    W["Worker<br/>sync · rules · scoring"]
    N["News service"]
    DB[("PostgreSQL")]
    D["Dashboard"]
    B["Discord bot"]
    E["Egress proxy<br/>allowlist · rate limit"]
  end
  LLM["Claude API"]
  TEAM["Sales team"]

  SH <-->|"sync every 60 s"| W
  AP --> W
  NEWS --> N
  MAIL --> W
  W <--> DB
  N --> DB
  D --> DB
  B <--> DB
  W <--> LLM
  W --> E
  N --> E
  TEAM -->|"look · approve · ask"| D
  TEAM <-->|"pings · chat"| B
```

Data comes in from the left. The worker cleans it, scores it and stores suggestions. The team sees them on the dashboard or gets a Discord ping. When someone approves, the change goes back to the sheet.

## Screenshots

| Suggestions: who to contact next, and why | Signals: scored news about tracked accounts |
| --- | --- |
| ![Suggestions](docs/suggestions.png) | ![Signals](docs/signals.png) |
| **Today: what needs a look now** | **Sources and health: one day of news, from pull to signal** |
| ![Today cards](docs/today-cards.png) | ![News funnel](docs/news-funnel.png) |

## Design choices

- **A human approves every action that costs money or touches a prospect.** Saley suggests, people decide.
- **One door to the internet.** All outside calls go through an egress proxy with an allowlist and per-host rate limits.
- **The dashboard reads with a read-only database role.** Only the worker can write.
- **Sheet writes are off by default** and only run on a copy of the sheet until they are switched on.
- **The LLM has a fallback.** If there is no API key, or the cost cap is reached, a rules-based scorer runs, and the result says so.

## Stack

Python · FastAPI · PostgreSQL · Alembic · React · TypeScript · Docker · GitHub Actions · Claude API · Apollo · Google Sheets API · Discord

## About me

I spent 2+ years as an engineer building Membrane. Then I moved into growth, so now I build the systems that sell it.

[LinkedIn](https://www.linkedin.com/in/trishi-reddy/)
