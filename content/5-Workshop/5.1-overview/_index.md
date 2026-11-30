---
aliases: ["/5-workshop/5.1-workshop-overview/"]
title: "Overview and acceptance"
date: 2026-11-25
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## What Will You Build?

In a fresh AWS account, CloudFormation creates a two-Availability-Zone VPC, an ARM64 ECS Fargate cluster, private S3 buckets, NAT Gateway/VPC Endpoints, RDS PostgreSQL, Valkey, CloudFront + WAF, an internal ALB, and all ECS services (Terminal, Gateway, Meeting/Admin API, Runtime, Bot, **VieGem ASR**, Agent/MCP/Flows, and optional LiveKit/VieNeu Voice). You can **copy the prebuilt `linux/arm64` images from GHCR (`workshop-arm64`)** straight into your own ECR via CloudShell (see [5.4A](../5.4-full-cloudformation/)) or build them from source. Names include `staging` because some templates and ECR permissions require that prefix; all resources still belong to your own account.

![TINA AWS Architecture](/images/5-Workshop/tina/tina-aws-architecture.jpg)

```text
Browser → CloudFront/WAF → Internal ALB → Terminal (ECS Fargate)
                                              ↓
                                  Gateway + meeting/admin API
                                    ↓           ↓        ↓
                             Runtime/ECS bot   RDS    Valkey
                                    ↓           ↓        ↓
                                  S3         VieGem   Agent/MCP/Flows
```

To evaluate the lab, verify that the stacks created in your own account succeed, the services reach their desired state, and the sign-in/meeting flow works. A stack in `CREATE_COMPLETE` only confirms that AWS provisioned the resources—it does not prove that all TINA functionality works.

After completing the sections below, this screenshot shows the stack list in your **lab account**:

{{< workshop-screenshot file="01-cloudformation-staging.png" description="TINA stacks you created and their statuses in CloudFormation." >}}

The next screenshot shows the service status inside your cluster:

{{< workshop-screenshot file="02-ecs-services.png" description="ECS services in your lab account, including desired and running tasks." >}}

## Service Selection & AWS Well-Architected Framework

| AWS Service | Role in TINA | Rationale |
| --- | --- | --- |
| **Amazon CloudFront + AWS WAF** | Global edge, HTTPS/TLS, web attack filtering | Hides the internal ALB behind a CloudFront VPC Origin with zero public application ports exposed and low free-tier cost. |
| **Amazon ECS on AWS Fargate (ARM64)** | Runs 15 containerized microservices (Web, Core, Bot, VieGem, Voice, Agent, Flows) | Serverless containers with no EC2 patching; ARM64 (Graviton) cuts compute cost by ~20% and spawns isolated Bot tasks per meeting. |
| **Amazon RDS PostgreSQL (`db.t4g.micro`)** | Stores meetings, finalized transcripts, notes, and users | Managed RDBMS with ACID transactions and full-text search; supports stop/start and automated snapshots. |
| **Amazon ElastiCache Valkey (`cache.t4g.micro`)** | Real-time transcript streaming & WebSocket pub/sub | Sub-millisecond latency for live captions; Valkey is ~20% cheaper than Redis OSS for equivalent sizing. |
| **Amazon S3 + VPC Gateway Endpoint** | Stores recordings, VieNeu TTS cache (`voice-replies/`), and artifacts | High durability at low cost (`$0.023/GB`), paired with Lifecycle policies and a free S3 Gateway Endpoint (no NAT traffic fees). |
| **Amazon Bedrock (`amazon.nova-lite-v1:0` / Claude)** | Live notes, summaries, bilingual translation, and Ask TINA | Pay-per-token serverless GenAI without 24/7 GPU servers, authenticated via IAM Task Roles with no static API keys. |
| **Amazon SES + Route 53 (optional extension)** | Post-meeting recap emails & custom domain DNS (`meettina.site`, DKIM/SPF/DMARC, ACM) | Ultra-low cost (SES ≈$0.02 per 200 emails, Route 53 $0.50/Hosted Zone) with built-in CloudWatch bounce/complaint reputation alarms. |
| **IAM, Secrets Manager, KMS, CloudWatch** | Identity, encryption, logging, metrics, and alerting | Eliminates hardcoded secrets from code/Git and centralizes observability and alarms. |

**Alignment with the AWS Well-Architected Framework:**
- **Security:** **Least Privilege** IAM Task Roles per service; RDS, Valkey, and all ECS tasks isolated in **Private Subnets**; credentials managed exclusively in Secrets Manager + KMS; CloudFront + WAF fronting an internal ALB.
- **Operational Excellence:** 100% reproducible **Infrastructure as Code (CloudFormation)**; centralized **CloudWatch** Logs/Metrics/Alarms; `staging-power.sh` automation for off-hours sleep/wake.
- **Reliability:** Multi-AZ **2-AZ VPC** networking, automatic ECS task replacement via container/ALB health checks, retained RDS snapshots, and durable S3 storage.
- **Performance Efficiency:** ARM64 (Graviton) compute, low-latency in-VPC Valkey streaming, and decoupled heavy speech workers (VieGem ASR, Voice) isolated from Web/Core.
- **Cost Optimization:** Modeled with the [AWS Pricing Calculator](https://calculator.aws/), combining ARM64 + Valkey + pay-per-token Bedrock, on-demand Bot tasks, **AWS Budgets** (50%/80%/100%), and thorough lab cleanup.

## Acceptance Criteria

- Your CloudFront URL loads the TINA site and allows signing in with a test Google account.
- The ECS core, runtime, and terminal services run stably, and the terminal target group is healthy.
- Create an authorized test meeting and observe the bot; if ASR is enabled, verify the transcript and note any errors encountered.
- Understand the cost drivers and cleanly delete all resources when finished.
