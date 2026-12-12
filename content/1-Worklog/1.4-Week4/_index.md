---
title: "Week 4 Worklog"
date: 2026-10-10
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
### Week 4 Objectives:

This week I moved from file processing to a near-real-time flow. The goal was a WebSocket pipeline that receives audio chunks, returns transcripts progressively and never loses segment order. I also wanted to measure p50/p95 latency, handle basic backpressure, and add logging/metrics so failures would be diagnosable.

### What I worked on this week:

| Day | What I did | Started | Done | Notes |
| --- | --- | --- | --- | --- |
| 2 | - I designed the WebSocket protocol with `start`, `audio_chunk`, `end`, `ack` and `error`. <br> - I added `session_id`, `sequence` and a timestamp to each message. <br> - I wrote a short document so client and server would not interpret messages differently. | 05/10/2026 | 05/10/2026 | [Docs](https://fastapi.tiangolo.com/advanced/websockets/) |
| 3 | - I implemented the `/ws/audio` endpoint in FastAPI, buffered audio per session and called the STT stub. <br> - It returns partial transcripts while receiving chunks and a final transcript at the end. <br> - I handled clients disconnecting mid-session. | 06/10/2026 | 06/10/2026 | [Docs](https://www.starlette.io/websockets/) |
| 4 | - I wrote a Python client that sends a WAV file in 100 ms chunks and simulates two speakers. <br> - I measured p50/p95 latency from sending a chunk to receiving a partial transcript. <br> - I added timeouts, buffer limits and basic backpressure. | 07/10/2026 | 07/10/2026 | [Docs](https://docs.python.org/3/library/asyncio.html) |
| 5 | - I added JSON structured logging, a `/healthz` endpoint and metrics for chunk count, segment count and latency. <br> - I ran three concurrent clients and recorded missing-chunk/ordering issues. <br> - I fixed them and reran the load test. | 08/10/2026 | 08/10/2026 | [Docs](https://docs.python.org/3/library/logging.html) |
| 6 | - I wrote `docs/realtime.md` describing the protocol, buffering architecture and latency results. <br> - I committed the code, test client and report. <br> - I listed a few optimization directions for Week 5. | 09/10/2026 | 09/10/2026 | [GitHub](https://github.com/poor-frog/TINA) |

### Week 4 Achievements:

The pipeline receives audio chunks and returns transcripts close to when the user speaks, good enough for an internal demo. From the measurements, latency depends mainly on chunk size and STT processing time; the local network was almost negligible. Basic backpressure and timeouts work, and segments stay in order with multiple clients.

What I did not do well was speed optimization: p95 was still higher than I wanted, especially when the buffer had to wait for enough chunks. Logging and metrics made that bottleneck visible. The protocol document also helped teammates integrate without asking me every time.

### Deliverables for TINA:

- `api/ws_audio.py`: the `/ws/audio` endpoint and buffering logic.
- `tools/ws_client.py`: an audio-chunk client for testing.
- `docs/realtime.md`: protocol, architecture and p50/p95 latency report.
- `docs/protocol.md`: `start`, `audio_chunk`, `end`, `ack` and `error` messages.

### Additional learning this week:

I reviewed Linux/WSL, Bash, `systemd`, `journalctl`, networking and Docker Compose because I spent a lot of time debugging processes this week. I also did the AWS CLI on EC2, Lambda shutdown + Slack, CloudWatch/Grafana and Route 53 Resolver labs, plus VM Import/Export, DMS/SCT and Tags/Resource Groups. Those labs helped me understand how to observe a service in a real environment, not just locally.
