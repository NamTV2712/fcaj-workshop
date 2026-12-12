---
title: "Week 5 Worklog"
date: 2026-10-17
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
### Week 5 Objectives:

This week I started using Amazon Bedrock to turn transcripts into summaries, decisions and action items. I wanted a stable JSON output the backend could parse, instead of the model writing a different shape every time. I also needed a small evaluation set to compare prompts/temperatures, and a guardrail to keep PII away from the model.

### What I worked on this week:

| Day | What I did | Started | Done | Notes |
| --- | --- | --- | --- | --- |
| 2 | - I read the Amazon Bedrock API, chose a suitable Claude model and created an IAM Role that only allows `bedrock:InvokeModel`. <br> - I wrote a Vietnamese prompt template with JSON output: `summary`, `decisions`, `action_items`, `owners`, `deadlines`. <br> - I defined transcript length limits and how to handle overly long transcripts. | 12/10/2026 | 12/10/2026 | [Docs](https://docs.aws.amazon.com/bedrock/) |
| 3 | - I implemented the `summarize` service, called Bedrock with retry/timeout and validated the returned JSON. <br> - I logged token usage and response time for each request. <br> - I tested three sample transcripts and recorded JSON parsing errors and fixes. | 13/10/2026 | 13/10/2026 | [Docs](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html) |
| 4 | - I built an evaluation set of 10 synthetic meetings with short transcripts. <br> - I defined a four-criterion rubric: content coverage, decisions, action items and hallucination. <br> - I compared two prompts and two temperature levels, recording results in a table. | 14/10/2026 | 14/10/2026 | Internal evaluation dataset |
| 5 | - I analyzed the results, picked the best prompt and noted where the model hallucinated. <br> - I added an email/phone redaction step before sending transcripts to Bedrock. <br> - I wrote a fallback prompt and handled invalid JSON. | 15/10/2026 | 15/10/2026 | [Docs](https://docs.aws.amazon.com/comprehend/latest/dg/how-pii.html) |
| 6 | - I wrote `docs/summary-eval.md` summarizing the rubric, results and prompt decision. <br> - I committed the service, prompts and evaluation set. <br> - I listed improvement directions for Week 6. | 16/10/2026 | 16/10/2026 | [GitHub](https://github.com/poor-frog/TINA) |

### Week 5 Achievements:

The summary service works with Bedrock and returns schema-valid JSON in most cases. I understand token cost better now: longer transcripts get expensive quickly, so they need truncation or splitting before invocation. Summary quality depends heavily on the prompt, and a lower temperature was more stable, though sometimes a bit dry.

What worried me was the model inventing action items when the transcript was vague. I added PII redaction and a fallback for invalid JSON, but I cannot guarantee it is perfect. The 10-meeting evaluation set is small, yet it let me choose a prompt based on criteria instead of intuition.

### Deliverables for TINA:

- `api/summarize.py`: the Bedrock call and JSON validation service.
- `prompts/summary_vi_v1.txt`, `prompts/summary_vi_v2.txt`: two prompt versions.
- `eval/summary_cases.json`: 10 synthetic meetings and evaluation criteria.
- `docs/summary-eval.md`: prompt/temperature comparison and failure cases.

### Additional learning this week:

I reviewed IAM + Tags, AWS Systems Manager and Session Manager, and practiced basic CloudFormation. I also revisited IAM Identity Center, Permissions Boundaries and IAM Role transfer conditions, since I had to create a Bedrock role this week. I did the Security Hub, WAF, AWS Backup, VPC Peering, Transit Gateway, CodePipeline and Storage Gateway labs for more context when designing infrastructure.
