---
title: "Week 1 Worklog"
date: 2026-09-19
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
### Week 1 Objectives:

The first week was about understanding where the meeting-notes problem actually hurts, instead of jumping straight to a technology choice. I wanted the team to agree on one transcript format, then build a small tool to validate the input data. By the end of the week, I aimed to lock down the MVP scope, the working repository and an 11-week plan.

### What I worked on this week:

| Day | What I did | Started | Done | Notes |
| --- | --- | --- | --- | --- |
| 2 | I interviewed five people I knew (students, lecturers, teammates) about how they take notes in meetings. Everyone complained about at least one of three things: forgetting action items, not being able to find a past discussion, or spending too long writing minutes. From those notes I wrote the first problem statement and a few personas for TINA. | 14/09/2026 | 14/09/2026 | Internal interview notes |
| 3 | I looked at how Google Meet, Zoom and Jitsi export transcripts, then created three sample JSON files with `speaker`, `start`, `end` and `text` fields. After comparing them, I wrote `schema/transcript.schema.json` so the whole team could use one format. | 15/09/2026 | 15/09/2026 | [JSON Schema](https://json-schema.org/) |
| 4 | I wrote `tools/parse_transcript.py` to read the JSON, compute speaking time per person, count words and try to detect questions/action items with regex. I added tests for missing timestamps and Vietnamese sentences with diacritics. | 16/09/2026 | 16/09/2026 | [Python Documentation](https://docs.python.org/3/) |
| 5 | I ran the parser on the three sample transcripts and plotted speaking time. Regex caught a fair number of questions but also produced false positives, especially when someone said "không" or made a joke. I recorded those cases to argue for a classification model later. | 17/09/2026 | 17/09/2026 | [Matplotlib Documentation](https://matplotlib.org/) |
| 6 | I set up the [TINA repository](https://github.com/poor-frog/TINA), wrote the README, created an issue board and agreed on commit conventions. At the end of the day I put together `docs/discovery.md` with the problem statement, personas, scope and 11-week plan, then reviewed it with my mentor before confirming Week 2. | 18/09/2026 | 18/09/2026 | [TINA repository](https://github.com/poor-frog/TINA) |

### Week 1 Achievements:

What I was happiest about was having a problem statement and personas grounded in real needs rather than guesses. The team also agreed on the transcript JSON Schema, so we would not have to change the data format every week. The first parser ran on all three sample files and produced a speaking-time report.

The weak spot was action-item detection: regex was wrong quite often. I did not solve it this week; I only logged the failing cases and proposed replacing regex with a classification model later. The repository, issue board and 11-week plan were ready for the team to start.

### Deliverables for TINA:

- `docs/discovery.md`: problem statement, personas, pain points and MVP scope.
- `schema/transcript.schema.json`: the standard transcript input format.
- `tools/parse_transcript.py`: a speaking-time and action-item analysis tool.
- `reports/speaking_time.png`: a chart illustrating results on the sample data.

### Additional learning this week:

I worked through the basic AWS modules: Introduction to AWS, Management Console, Generative AI with Kiro and AWS Optimization. In parallel I reviewed Transformer/GPT/BERT, classical ML algorithms, SHAP, A/B Testing, RAG and FastAPI. Attention seemed directly useful for keeping conversational context, while RAG and FastAPI were clearly going to matter for TINA later.
