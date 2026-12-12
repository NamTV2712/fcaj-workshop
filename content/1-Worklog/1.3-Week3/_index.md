---
title: "Week 3 Worklog"
date: 2026-10-03
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
### Week 3 Objectives:

- Validate whether a bot can join a meeting and identify Playwright's technical limits.
- Design the v1 data schema for meetings, participants, transcripts and notes.
- Run a local stack with the web API and PostgreSQL via Docker Compose.
- Write an ADR for the bot approach so the team shares the same direction.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Build an HTML mock meeting page for bot experiments. <br> - Write a headless Playwright script that opens the page, reads the participant list and chat, and records join/leave events. <br> - Confirm Playwright cannot directly capture tab audio; note the alternatives: virtual audio device, a dedicated bot or a meeting API. | 28/09/2026 | 28/09/2026 | [Playwright](https://playwright.dev/python/) |
| 3 | - Design schema v1: `meetings`, `participants`, `transcript_segments`, `notes`. <br> - Write the SQL migration, create foreign keys and an index on `meeting_id` + `start_ms`. <br> - Test the schema with local PostgreSQL and sample transcript data. | 29/09/2026 | 29/09/2026 | [PostgreSQL Documentation](https://www.postgresql.org/docs/) |
| 4 | - Write a Dockerfile for FastAPI and a `docker-compose.yml` with `web` + `postgres`. <br> - Add health checks, volumes and sample environment variables. <br> - Write a script to import transcript JSON into the database and run an end-to-end test. | 30/09/2026 | 30/09/2026 | [Docker Compose](https://docs.docker.com/compose/) |
| 5 | - Write ADR-001: compare Playwright + virtual audio, a meeting bot SDK/API and a separate audio capture path. <br> - Choose the MVP direction and record risks around terms of service, reliability and cost. <br> - Review the ADR with the mentor. | 01/10/2026 | 01/10/2026 | [Architecture Decision Records](https://adr.github.io/) |
| 6 | - Review the schema with the team and adjust foreign keys and indexes based on feedback. <br> - Write `docs/data-model.md` describing table relationships and the data lifecycle. <br> - Commit the schema, Compose file and ADR to the repository. | 02/10/2026 | 02/10/2026 | Team internal repository |

### Week 3 Achievements:

- Clearly understand Playwright's limitations for audio capture and the alternatives.
- Have a v1 schema running on PostgreSQL with sample data.
- The local `web + postgres` stack runs reliably and imports transcripts.
- ADR-001 aligns the team on the bot direction for the MVP.
- Learned how to organize migrations and indexes for larger data volumes.

### Deliverables for TINA:

- `db/migrations/001_init.sql`: v1 schema and indexes.
- `docker-compose.yml`, `Dockerfile`: local environment for the web API and PostgreSQL.
- `docs/adr/ADR-001-meeting-bot.md`: bot direction and risks.
- `bot/playwright_spike.py`: bot experiment script on the mock meeting page.

### Additional learning this week:

- **Hosting a Static Website with Amazon S3** and **Creating a Database with Amazon RDS** labs.
- **Optimizing Compute Costs with Amazon Lightsail** and **Automating Application Scaling with Amazon EC2 Auto Scaling** labs.
- Review WSL 2 + Ubuntu, basic Linux commands and Docker images/containers/volumes.
