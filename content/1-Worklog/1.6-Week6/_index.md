---
title: "Week 6 Worklog"
date: 2026-10-25
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
### Week 6 Objectives:

After having summaries, I wanted users to ask about a meeting instead of only reading a generated recap. This week I built **Ask TINA** with RAG over transcripts, returning answers with timestamp citations so they can be verified. I also needed to measure retrieval quality and handle insufficient evidence, so the model would not make up an answer.

### What I worked on this week:

| Day | What I did | Started | Done | Notes |
| --- | --- | --- | --- | --- |
| 2 | - I chunked transcripts by speaker turn while keeping `speaker`, `start_ms` and `end_ms` metadata. <br> - I chose a local embedding model (sentence-transformers) to control cost and privacy. <br> - I noted how to handle overly long chunks and sentences cut mid-turn. | 19/10/2026 | 19/10/2026 | [Docs](https://www.sbert.net/) |
| 3 | - I built a vector index with FAISS/Chroma for each meeting. <br> - I wrote an `/ask` endpoint that accepts `meeting_id` and a question, returning an answer with a citation list. <br> - I tested five sample questions and checked whether citations pointed to the right segments. | 20/10/2026 | 20/10/2026 | [Docs](https://faiss.ai/) |
| 4 | - I created 20 evaluation questions from five transcripts, split into direct, reasoning and out-of-scope questions. <br> - I measured retrieval recall@3 and manually judged answer correctness. <br> - I recorded cases where retrieval picked the wrong context. | 21/10/2026 | 21/10/2026 | Internal evaluation dataset |
| 5 | - I added a similarity threshold and an "insufficient evidence" response when support was weak. <br> - I tested out-of-scope and ambiguous questions. <br> - I recorded results and proposed chunking/embedding improvements. | 22/10/2026 | 22/10/2026 | [GitHub](https://github.com/poor-frog/TINA) |
| 6 | - I wrote `docs/ask-tina.md` describing the RAG architecture, citation format and evaluation results. <br> - I committed the endpoint, index and evaluation set. <br> - I sketched a knowledge-graph direction for Week 9. | 23/10/2026 | 23/10/2026 | [GitHub](https://github.com/poor-frog/TINA) |

### Week 6 Achievements:

Ask TINA answers questions from each meeting's transcript with timestamp citations, so users can jump back to the exact passage. Retrieval quality was better than I expected on direct questions, but clearly weaker when the answer required reasoning across several turns. recall@3 showed where chunking lost context.

The part I was most happy with was the "insufficient evidence" behavior: when similarity is low, the system says it could not find support instead of guessing. The documentation and evaluation set also lay a foundation for the Week 9 knowledge graph, although a few ambiguous questions still do not work well.

### Deliverables for TINA:

- `api/ask.py`: the `/ask` endpoint with citations.
- `rag/index.py`: chunking, embedding and vector indexing.
- `eval/ask_cases.json`: 20 evaluation questions and reference answers.
- `docs/ask-tina.md`: architecture, citation format and retrieval report.

### Additional learning this week:

I reviewed Amazon FSx, Data Lakes on S3 and DynamoDB, and compared them with RDS for meeting data. I also looked at Savings Plans/Reserved Instances, right-sizing, and cost tracking with Budgets/Cost Explorer. The AWS Glue, Amazon Athena, monolith migration, microservices and data refactoring labs gave me more context for handling larger data later.
