---
title: "Week 2 Worklog"
date: 2026-09-26
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
### Week 2 Objectives:

After Week 1 I knew what transcript data looked like, but not whether Vietnamese STT was good enough for TINA. This week I wanted to run Whisper on a few short meeting clips, measure WER and choose a chunk size that would work for the pipeline. I also aimed to package a `/transcribe` API and store sample audio on S3 so the team could reuse it.

### What I worked on this week:

| Day | What I did | Started | Done | Notes |
| --- | --- | --- | --- | --- |
| 2 | - I installed `faster-whisper` in WSL2 and prepared three short Vietnamese clips (10–30 seconds) from self-created data. <br> - I ran the `small` and `medium` models and measured CPU processing time. <br> - I recorded model size and RAM usage. | 21/09/2026 | 21/09/2026 | [GitHub](https://github.com/SYSTRAN/faster-whisper) |
| 3 | - I listened back to each clip and scored WER by hand, focusing on Vietnamese diacritics, domain terms and proper nouns. <br> - I compared 5s, 10s and 30s chunks for latency, smoothness and segments cut mid-sentence. <br> - I kept noise and overlapping speakers in a separate note because I could not handle them yet. | 22/09/2026 | 22/09/2026 | [GitHub](https://github.com/openai/whisper) |
| 4 | - I wrote a FastAPI `/transcribe` endpoint that accepts an audio file and returns `text`, `segments` and `language`. <br> - It limits uploads to 10 MB and accepts only WAV/MP3. <br> - I added error branches for silent or too-short files. | 23/09/2026 | 23/09/2026 | [Docs](https://fastapi.tiangolo.com/) |
| 5 | - I created a lab S3 bucket and an IAM Role that can only read/write under the `audio-samples/` prefix. <br> - I uploaded the three clips, called the endpoint with files downloaded from S3 and measured response time. <br> - I noted the estimated STT and storage cost. | 24/09/2026 | 24/09/2026 | [Docs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) |
| 6 | - I wrote `docs/stt-benchmark.md` with WER, latency and the recommended chunk configuration. <br> - I cleaned up the test bucket/IAM Role and checked Billing. <br> - I sketched the pipeline audio chunk → STT → segment → database for Week 3. | 25/09/2026 | 25/09/2026 | [Docs](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/) |

### Week 2 Achievements:

I now know where Whisper works well in Vietnamese and where it breaks. Short, clean sentences came out reasonably well, but proper nouns and domain terms were often misspelled, and overlapping speech lost words almost completely. From the comparison table I picked 10-second chunks: 5 seconds was faster but cut too many sentences, while 30 seconds made the UI feel slow.

The `/transcribe` API runs locally and is ready to integrate. I also understand better how to use an IAM Role instead of access keys when reading audio from S3. The benchmark and pipeline proposal are documented, so Week 3 does not need to start from scratch.

### Deliverables for TINA:

- `docs/stt-benchmark.md`: model, chunk size, WER and latency comparison.
- `api/transcribe.py`: the `/transcribe` endpoint with validation and error handling.
- `audio-samples/`: three sample clips and reference transcripts.
- A proposed STT pipeline with an initial cost estimate.

### Additional learning this week:

I reviewed IAM, VPC, EC2 and IAM Roles, and practiced a bit more with Cloud9. On the NLP side I finished four Coursera courses: Classification & Vector Spaces, Probabilistic Models, Sequence Models and Attention Models. I also reread **Attention Is All You Need** and noted what could apply to STT/transcripts, especially how a model keeps context across segments.
