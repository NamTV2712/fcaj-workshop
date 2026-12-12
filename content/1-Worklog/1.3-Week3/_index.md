---
title: "Week 3 Worklog"
date: 2026-10-03
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
### Week 3 Objectives:

This week I wanted to test an important assumption: can a bot join a meeting through Playwright, and if so, where are the limits? In parallel, I needed to settle the v1 data schema for meetings, participants, transcripts and notes. I also aimed to get a local stack running with Docker Compose and write an ADR so the team shared the same direction.

### What I worked on this week:

| Day | What I did | Started | Done | Notes |
| --- | --- | --- | --- | --- |
| 2 | - I built an HTML mock meeting page to test the bot. <br> - I wrote a headless Playwright script to open it, read the participant list/chat and record join/leave events. <br> - I confirmed Playwright cannot directly capture tab audio; I noted three alternatives: a virtual audio device, a dedicated bot, or a meeting API. | 28/09/2026 | 28/09/2026 | [Docs](https://playwright.dev/python/) |
| 3 | - I designed schema v1 with `meetings`, `participants`, `transcript_segments` and `notes`. <br> - I wrote the SQL migration, foreign keys and an index on `meeting_id` + `start_ms`. <br> - I tested it with local PostgreSQL and sample transcript data. | 29/09/2026 | 29/09/2026 | [Docs](https://www.postgresql.org/docs/) |
| 4 | - I wrote a Dockerfile for FastAPI and a `docker-compose.yml` with `web` + `postgres`. <br> - I added health checks, volumes and sample environment variables. <br> - I wrote a transcript import script and ran an end-to-end test. | 30/09/2026 | 30/09/2026 | [Docs](https://docs.docker.com/compose/) |
| 5 | - I wrote ADR-001 comparing three bot directions: Playwright + virtual audio, a meeting bot SDK/API, and a separate audio capture path. <br> - I picked the MVP direction and recorded risks around terms of service, reliability and cost. <br> - I reviewed the ADR with my mentor. | 01/10/2026 | 01/10/2026 | [Docs](https://adr.github.io/) |
| 6 | - I reviewed the schema with the team and adjusted foreign keys and indexes after feedback. <br> - I wrote `docs/data-model.md` describing the table relationships and data lifecycle. <br> - I committed the schema, Compose file and ADR to the [TINA repository](https://github.com/poor-frog/TINA). | 02/10/2026 | 02/10/2026 | [GitHub](https://github.com/poor-frog/TINA) |

### Week 3 Achievements:

The clearest result was understanding that Playwright only solves the browser-control part, not audio capture. That saved the team from going further down the wrong path. Schema v1 runs on PostgreSQL with sample data, and the `web + postgres` stack became stable after a few health-check fixes.

ADR-001 took the most care this week because it affects the whole architecture later. I was not confident the bot approach would be stable in a real environment, so I documented the risks instead of drawing a premature conclusion. Organizing migrations and indexes also prepared me for larger data volumes in later weeks.

### Deliverables for TINA:

- `db/migrations/001_init.sql`: v1 schema and indexes.
- `docker-compose.yml`, `Dockerfile`: local environment for the web API and PostgreSQL.
- `docs/adr/ADR-001-meeting-bot.md`: bot direction and risks.
- `bot/playwright_spike.py`: bot experiment script on the mock meeting page.

### Additional learning this week:

I did the **Hosting a Static Website with Amazon S3** and **Creating a Database with Amazon RDS** labs, then added **Optimizing Compute Costs with Amazon Lightsail** and **Automating Application Scaling with Amazon EC2 Auto Scaling**. I also reviewed WSL 2 + Ubuntu, basic Linux commands and how Docker manages images/containers/volumes, since I used them almost every day this week.
