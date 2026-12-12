---
title: "Week 4 Worklog"
date: 2026-10-10
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
### Week 4 Objectives:

- Build a near-real-time transcript pipeline over WebSocket.
- Guarantee segment ordering and handle backpressure and timeouts.
- Measure p50/p95 latency and identify pipeline bottlenecks.
- Add logging, health checks and metrics for easier diagnosis.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Design the WebSocket protocol: `start`, `audio_chunk`, `end`, `ack` and `error`. <br> - Add `session_id`, `sequence` and timestamp to each message. <br> - Write a short protocol document shared by client and server. | 05/10/2026 | 05/10/2026 | [FastAPI WebSockets](https://fastapi.tiangolo.com/advanced/websockets/) |
| 3 | - Implement the `/ws/audio` endpoint in FastAPI, buffer audio per session and call the STT stub. <br> - Return partial transcripts while receiving chunks and a final transcript at the end. <br> - Handle clients disconnecting mid-session. | 06/10/2026 | 06/10/2026 | [Starlette WebSockets](https://www.starlette.io/websockets/) |
| 4 | - Write a Python client that sends a WAV file in 100 ms chunks and simulates two speakers. <br> - Measure p50/p95 latency from sending a chunk to receiving a partial transcript. <br> - Add timeouts, buffer limits and basic backpressure. | 07/10/2026 | 07/10/2026 | [Python asyncio](https://docs.python.org/3/library/asyncio.html) |
| 5 | - Add JSON structured logging, a `/healthz` endpoint and simple metrics (chunk count, segment count, latency). <br> - Run three concurrent clients and record missing-chunk/segment-order issues. <br> - Fix the issues and rerun the load test. | 08/10/2026 | 08/10/2026 | [Python logging](https://docs.python.org/3/library/logging.html) |
| 6 | - Write `docs/realtime.md` describing the protocol, buffering architecture and latency results. <br> - Commit the code, test client and report. <br> - Propose optimization directions for Week 5. | 09/10/2026 | 09/10/2026 | Team internal repository |

### Week 4 Achievements:

- Have a WebSocket pipeline that receives audio chunks and returns transcripts in near real time.
- Understand pipeline latency and its drivers: chunk size, STT processing and network.
- Handle basic backpressure and timeouts without losing segment order.
- Have logging/metrics to diagnose issues when multiple clients run.
- The protocol document makes integration easier for other team members.

### Deliverables for TINA:

- `api/ws_audio.py`: the `/ws/audio` endpoint and buffering logic.
- `tools/ws_client.py`: an audio-chunk client for testing.
- `docs/realtime.md`: protocol, architecture and p50/p95 latency report.
- `docs/protocol.md`: `start`, `audio_chunk`, `end`, `ack` and `error` messages.

### Additional learning this week:

- Review Linux/WSL, Bash, `systemd`, `journalctl`, networking and Docker Compose.
- AWS CLI on EC2, Lambda shutdown + Slack, CloudWatch/Grafana and Route 53 Resolver labs.
- VM Import/Export, DMS/SCT and Tags/Resource Groups labs.
