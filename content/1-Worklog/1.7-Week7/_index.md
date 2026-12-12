---
title: "Week 7 Worklog"
date: 2026-10-31
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
### Week 7 Objectives:

This week I stepped back from feature code to look at TINA as a system. I wanted to finalize the AWS architecture, document the main flows and estimate costs for two usage scenarios. I also needed to create a CloudFormation skeleton, a minimal CI workflow, and prepare the baseline for U4 – Retained Meeting Experience.

### What I worked on this week:

| Day | What I did | Started | Done | Notes |
| --- | --- | --- | --- | --- |
| 2 | - I drew the AWS architecture: CloudFront + WAF → ALB → ECS Fargate for `web`, `bot` and `agent`; behind them RDS PostgreSQL, ElastiCache Valkey, S3, Bedrock and SES. <br> - I added VPC endpoints for S3/ECR and documented the REST/WebSocket/audio flows. <br> - I reviewed the diagram with the team to confirm the MVP components. | 26/10/2026 | 26/10/2026 | [Docs](https://aws.amazon.com/architecture/) |
| 3 | - I estimated costs with the AWS Pricing Calculator for two scenarios: a 2-hour/day demo and an 8-hour/day workload. <br> - I identified the main cost drivers: Fargate, NAT Gateway, Bedrock and storage. <br> - I recorded assumptions about meeting count, duration and user count. | 27/10/2026 | 27/10/2026 | [Docs](https://calculator.aws/) |
| 4 | - I wrote the CloudFormation skeleton `infra/lab/foundation.yaml` with S3, ECR and IAM Roles for the tasks. <br> - I created a GitHub Actions CI workflow running lint, pytest and docker build, with no production deploy. <br> - I validated the template and cleaned up lab resources. | 28/10/2026 | 28/10/2026 | [Docs](https://docs.aws.amazon.com/cloudformation/) |
| 5 | - I created the U4 workspace on branch `feature/u4-retained-meeting`, synced `main` and recorded the baseline commit. <br> - I installed dependencies, ran backend/extension checks and logged baseline issues. <br> - I read the U4 acceptance criteria and identified dependencies on U1/U2/U3/U5. | 29/10/2026 | 29/10/2026 | [GitHub](https://github.com/poor-frog/TINA) |
| 6 | - I designed the history/detail/export/delete/receipt/navigation flows and loading/error states. <br> - I defined NFRs for access control, pagination, retention, reliability, accessibility and performance. <br> - I wrote `docs/u4-design.md` and reviewed it with my mentor before confirming the plan. | 30/10/2026 | 30/10/2026 | [GitHub](https://github.com/poor-frog/TINA) |

### Week 7 Achievements:

The team now has a unified v1.0 AWS architecture that follows the proposal and is clear enough to start building. I also have a cost model for two scenarios and know which components dominate spending, so optimization later has a target. The CloudFormation skeleton and basic CI give everyone a shared starting point instead of each person building their own setup.

U4 took more time than expected because I had to reread old code and establish the baseline. I recorded the commit, environment and existing issues, and wrote a design document with acceptance criteria, flows and NFRs. The implementation plan is confirmed, but I know it will still change once coding starts.

### Deliverables for TINA:

- `docs/architecture.md` and the v1.0 architecture diagram.
- `docs/cost-model.md`: cost estimates and assumptions.
- `infra/lab/foundation.yaml`, `.github/workflows/ci.yml`.
- `docs/u4-baseline.md`, `docs/u4-design.md`.

### Additional learning this week:

I reviewed SQS, SNS, EventBridge, retries and DLQs for event processing. I also revisited CloudFormation, ECS/Fargate, RDS/ElastiCache, CloudFront/WAF, SES and Route 53 because they appeared in the architecture diagram. At the end of the week I read more about architecture design, NFRs and the technical document review process.
