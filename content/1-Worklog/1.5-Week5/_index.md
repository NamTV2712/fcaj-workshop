---
title: "Week 5 Worklog"
date: 2026-10-17
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
### Week 5 Objectives:

- Integrate Amazon Bedrock to generate summaries, decisions and action items from transcripts.
- Design a stable prompt and JSON schema for the output.
- Build a small evaluation set and compare prompts/temperatures.
- Add PII guardrails and a fallback when the model returns invalid JSON.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Read the Amazon Bedrock API, choose a suitable Claude model and create an IAM Role that only allows `bedrock:InvokeModel`. <br> - Write a Vietnamese prompt template with JSON output: `summary`, `decisions`, `action_items`, `owners`, `deadlines`. <br> - Define transcript length limits and how to handle overly long transcripts. | 12/10/2026 | 12/10/2026 | [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/) |
| 3 | - Implement the `summarize` service, call Bedrock with retry/timeout and validate the returned JSON. <br> - Log token usage and response time per request. <br> - Test with three sample transcripts and record JSON parsing errors and fixes. | 13/10/2026 | 13/10/2026 | [Bedrock InvokeModel](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html) |
| 4 | - Build an evaluation set of 10 synthetic meetings with short transcripts. <br> - Define a four-criterion rubric: content coverage, decisions, action items and hallucination. <br> - Compare two prompts and two temperature levels, recording results in a table. | 14/10/2026 | 14/10/2026 | Internal evaluation dataset |
| 5 | - Analyze the evaluation results, identify the best prompt and the cases where the model hallucinated. <br> - Add an email/phone redaction step before sending transcripts to Bedrock. <br> - Write a fallback prompt and handle invalid JSON. | 15/10/2026 | 15/10/2026 | [Amazon Comprehend PII](https://docs.aws.amazon.com/comprehend/latest/dg/how-pii.html) |
| 6 | - Write `docs/summary-eval.md` summarizing the rubric, results and prompt decision. <br> - Commit the service, prompts and evaluation set. <br> - Propose improvement directions for Week 6. | 16/10/2026 | 16/10/2026 | Team internal repository |

### Week 5 Achievements:

- Have a working meeting-summary service backed by Amazon Bedrock.
- Understand token cost and the factors affecting summary quality.
- Selected a better prompt/temperature based on a rubric rather than intuition.
- Have PII redaction guardrails and a fallback for invalid model JSON.
- Have an evaluation report to guide prompt improvements in later weeks.

### Deliverables for TINA:

- `api/summarize.py`: the Bedrock call and JSON validation service.
- `prompts/summary_vi_v1.txt`, `prompts/summary_vi_v2.txt`: two prompt versions.
- `eval/summary_cases.json`: 10 synthetic meetings and evaluation criteria.
- `docs/summary-eval.md`: prompt/temperature comparison and failure cases.

### Additional learning this week:

- Review IAM + Tags, AWS Systems Manager and Session Manager; practice basic CloudFormation.
- Review IAM Identity Center, Permissions Boundaries and IAM Role transfer conditions.
- Security Hub, WAF, AWS Backup; VPC Peering, Transit Gateway; CodePipeline and Storage Gateway labs.
