---
title: "Week 6 Worklog"
date: 2026-10-25
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
### Week 6 Objectives:

- Build **Ask TINA** with RAG over transcript data.
- Return answers with timestamp citations so users can verify them.
- Evaluate retrieval quality and behavior when evidence is insufficient.
- Propose a knowledge-graph direction for a later phase.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Chunk transcripts by speaker turn while keeping `speaker`, `start_ms` and `end_ms` metadata. <br> - Choose a local embedding model (sentence-transformers) to control cost and privacy. <br> - Note how to handle overly long chunks and sentences cut mid-turn. | 19/10/2026 | 19/10/2026 | [Docs](https://www.sbert.net/) |
| 3 | - Build a vector index with FAISS/Chroma for each meeting. <br> - Write an `/ask` endpoint that accepts `meeting_id` and a question, returning an answer with a citation list. <br> - Test with five sample questions and verify that citations point to the correct segments. | 20/10/2026 | 20/10/2026 | [Docs](https://faiss.ai/) |
| 4 | - Create 20 evaluation questions from five transcripts, split into direct, reasoning and out-of-scope questions. <br> - Measure retrieval recall@3 and manually judge answer correctness. <br> - Record cases where retrieval picked the wrong context. | 21/10/2026 | 21/10/2026 | Internal evaluation dataset |
| 5 | - Add a similarity threshold and an "insufficient evidence" response when support is weak. <br> - Test out-of-scope and ambiguous questions. <br> - Record results and propose chunking/embedding improvements. | 22/10/2026 | 22/10/2026 | [TINA repo](https://github.com/poor-frog/TINA) |
| 6 | - Write `docs/ask-tina.md` describing the RAG architecture, citation format and evaluation results. <br> - Commit the endpoint, index and evaluation set. <br> - Propose a knowledge-graph direction for Week 9. | 23/10/2026 | 23/10/2026 | [TINA repo](https://github.com/poor-frog/TINA) |

### Week 6 Achievements:

- Have an Ask TINA prototype that answers questions from each meeting's transcript.
- Answers include timestamp citations so users can verify the source.
- Understand retrieval quality through recall@3 and the cases that retrieve the wrong context.
- Have safe behavior when evidence is insufficient instead of hallucinating an answer.
- Have documentation and an evaluation set that lay the foundation for the Week 9 knowledge graph.

### Deliverables for TINA:

- `api/ask.py`: the `/ask` endpoint with citations.
- `rag/index.py`: chunking, embedding and vector indexing.
- `eval/ask_cases.json`: 20 evaluation questions and reference answers.
- `docs/ask-tina.md`: architecture, citation format and retrieval report.

### Additional learning this week:

- Review Amazon FSx, Data Lakes on S3 and DynamoDB; compare them with RDS for meeting data.
- Review Savings Plans/Reserved Instances, right-sizing and cost tracking with Budgets/Cost Explorer.
- AWS Glue, Amazon Athena, monolith migration, microservices and data refactoring labs.
