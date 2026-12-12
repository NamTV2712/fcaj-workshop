---
title: "Week 1 Worklog"
date: 2026-09-19
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---
### Week 1 Objectives:

- Define the meeting-notes problem clearly and set the initial discovery scope for TINA.
- Standardize the transcript input format so the whole team can share it.
- Build the first transcript analysis tool and measure basic metrics.
- Set up the repository, working conventions and an 11-week plan.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Quickly interview five people (students, lecturers, team members) about their meeting-note habits. <br> - Summarize three main pain points: missed action items, difficulty finding past discussions, and time spent writing minutes. <br> - Write the initial problem statement and personas for TINA. | 14/09/2026 | 14/09/2026 | Internal interview notes |
| 3 | - Survey transcript formats from Google Meet, Zoom and Jitsi. <br> - Create three sample JSON files with `speaker`, `start`, `end` and `text` fields. <br> - Write `schema/transcript.schema.json` to standardize the input data. | 15/09/2026 | 15/09/2026 | [JSON Schema](https://json-schema.org/) |
| 4 | - Write `tools/parse_transcript.py`: read JSON, compute speaking time per person, count words and detect questions/action items with regex. <br> - Add unit tests for missing timestamps and Vietnamese sentences with diacritics. | 16/09/2026 | 16/09/2026 | [Python Documentation](https://docs.python.org/3/) |
| 5 | - Run the parser on three sample transcripts, plot speaking time and turn distribution. <br> - Record regex false positives/false negatives when detecting action items. <br> - Propose replacing regex with a classification model in a later phase. | 17/09/2026 | 17/09/2026 | [Matplotlib Documentation](https://matplotlib.org/) |
| 6 | - Initialize the `tina-spike` repository, write the README, create an issue board and commit conventions. <br> - Write `docs/discovery.md` covering the problem statement, personas, scope and 11-week plan. <br> - Review with the mentor and confirm the technical goals for Week 2. | 18/09/2026 | 18/09/2026 | Team internal repository |

### Week 1 Achievements:

- Have a clear problem statement and personas grounded in real meeting-note needs.
- Agreed on a shared transcript JSON Schema for all team members.
- The first parser runs on three sample transcripts and produces a speaking-time report.
- Identified the limits of regex for understanding meeting semantics.
- The repository, issue board and 11-week plan are ready.

### Deliverables for TINA:

- `docs/discovery.md`: problem statement, personas, pain points and MVP scope.
- `schema/transcript.schema.json`: the standard transcript input format.
- `tools/parse_transcript.py`: a speaking-time and action-item analysis tool.
- `reports/speaking_time.png`: a chart illustrating results on the sample data.

### Additional learning this week:

- Complete the basic AWS modules: Introduction to AWS, Management Console, Generative AI with Kiro and AWS Optimization.
- Review Transformer/GPT/BERT, classical ML algorithms, SHAP, A/B Testing, RAG and FastAPI.
- Note the concepts applicable to TINA: attention for conversational context, RAG for question answering and FastAPI for the backend.
