---
title: "Week 7 Worklog"
date: 2026-10-31
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
### Week 7 Objectives:

- Finalize the AWS architecture for TINA and document the main flows.
- Estimate costs for two usage scenarios.
- Create a CloudFormation skeleton and CI for the lab infrastructure.
- Prepare the baseline and design for U4 – Retained Meeting Experience.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Draw the AWS architecture: CloudFront + WAF → ALB → ECS Fargate for `web`, `bot` and `agent`; RDS PostgreSQL, ElastiCache Valkey, S3, Bedrock and SES. <br> - Add VPC endpoints for S3/ECR and document the REST/WebSocket/audio flows. <br> - Review the diagram with the team and confirm the MVP components. | 26/10/2026 | 26/10/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 3 | - Estimate costs with the AWS Pricing Calculator for two scenarios: a 2-hour/day demo and an 8-hour/day workload. <br> - Identify the main cost drivers: Fargate, NAT Gateway, Bedrock and storage. <br> - Record assumptions about meeting count, duration and user count. | 27/10/2026 | 27/10/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 4 | - Write the CloudFormation skeleton `infra/lab/foundation.yaml` with S3, ECR and IAM Roles for the tasks. <br> - Create a GitHub Actions CI workflow running lint, pytest and docker build; do not deploy to production. <br> - Validate the template and clean up lab resources. | 28/10/2026 | 28/10/2026 | [AWS CloudFormation](https://docs.aws.amazon.com/cloudformation/) |
| 5 | - Create the U4 workspace on branch `feature/u4-retained-meeting`, sync `main` and record the baseline commit. <br> - Install dependencies, run backend/extension checks and log baseline issues. <br> - Read U4 acceptance criteria and identify dependencies on U1/U2/U3/U5. | 29/10/2026 | 29/10/2026 | Team internal repository |
| 6 | - Design the history/detail/export/delete/receipt/navigation flows and loading/error states. <br> - Define NFRs: access control, pagination, retention, reliability, accessibility and performance. <br> - Write `docs/u4-design.md`, review it with the mentor and confirm the implementation plan. | 30/10/2026 | 30/10/2026 | Team internal repository |

### Week 7 Achievements:

- Have a unified v1.0 AWS architecture for TINA that follows the proposal.
- Have a cost model for two scenarios and know which components dominate spending.
- Have a basic CloudFormation skeleton and CI workflow for the whole team.
- Have a clear U4 baseline covering the commit, environment and existing issues.
- Have a U4 design document with acceptance criteria, flows and NFRs.

### Deliverables for TINA:

- `docs/architecture.md` and the v1.0 architecture diagram.
- `docs/cost-model.md`: cost estimates and assumptions.
- `infra/lab/foundation.yaml`, `.github/workflows/ci.yml`.
- `docs/u4-baseline.md`, `docs/u4-design.md`.

### Additional learning this week:

- Review SQS, SNS, EventBridge, retries and DLQs for event processing.
- Review CloudFormation, ECS/Fargate, RDS/ElastiCache, CloudFront/WAF, SES and Route 53.
- Review architecture design, NFRs and the technical document review process.
