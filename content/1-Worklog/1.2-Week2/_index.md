---
title: "Week 2 Worklog"
date: 2026-09-26
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
### Week 2 Objectives:

- Evaluate Whisper's Vietnamese recognition quality on realistic meeting data.
- Choose a chunk configuration suitable for a near-real-time pipeline.
- Package the `/transcribe` API and store sample audio on S3 for team reuse.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Install `faster-whisper` in WSL2 and prepare three short Vietnamese clips (10–30 seconds) from self-created data. <br> - Run the `small` and `medium` models and measure CPU processing time. <br> - Record model size and RAM usage. | 21/09/2026 | 21/09/2026 | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) |
| 3 | - Manually evaluate WER on the three clips, focusing on Vietnamese diacritics, domain terms and proper nouns. <br> - Compare 5s, 10s and 30s chunks: latency, smoothness and the number of segments cut mid-sentence. <br> - Note the impact of noise and overlapping speakers. | 22/09/2026 | 22/09/2026 | [OpenAI Whisper](https://github.com/openai/whisper) |
| 4 | - Write a FastAPI `/transcribe` endpoint that accepts an audio file and returns JSON with `text`, `segments` and `language`. <br> - Limit uploads to 10 MB and accept only WAV/MP3. <br> - Add error handling for silent or too-short audio. | 23/09/2026 | 23/09/2026 | [FastAPI](https://fastapi.tiangolo.com/) |
| 5 | - Create a lab S3 bucket and an IAM Role that only allows read/write under the `audio-samples/` prefix. <br> - Upload the three sample clips, test the endpoint with files downloaded from S3 and measure response time. <br> - Note the estimated cost of STT and audio storage. | 24/09/2026 | 24/09/2026 | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) |
| 6 | - Write `docs/stt-benchmark.md` summarizing WER, latency and the recommended chunk configuration. <br> - Clean up the test bucket/IAM Role and check Billing. <br> - Propose the pipeline: audio chunk → STT → segment → database. | 25/09/2026 | 25/09/2026 | [AWS Billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/) |

### Week 2 Achievements:

- Understand Whisper's Vietnamese STT quality on short meeting data and its common failure cases.
- Selected a chunk configuration that balances latency and accuracy.
- Have a local `/transcribe` API ready to integrate into the pipeline.
- Understand how to use an IAM Role instead of access keys when reading audio from S3.
- Have a benchmark table and a clear pipeline proposal for Week 3.

### Deliverables for TINA:

- `docs/stt-benchmark.md`: model, chunk size, WER and latency comparison.
- `api/transcribe.py`: the `/transcribe` endpoint with validation and error handling.
- `audio-samples/`: three sample clips and reference transcripts.
- A proposed STT pipeline with an initial cost estimate.

### Additional learning this week:

- Review IAM, VPC, EC2 and IAM Roles; practice with Cloud9.
- Complete four Coursera NLP courses: Classification & Vector Spaces, Probabilistic Models, Sequence Models and Attention Models.
- Read the **Attention Is All You Need** paper and note its connection to STT/transcripts.
