# TaskFlow Cloud Platform - Complete Portfolio

**A production-ready cloud platform demonstrating the full lifecycle of building and scaling cloud infrastructure - from MVP to multi-team enterprise**

---

## The Journey

This portfolio tells the story of building a complete cloud platform for a growing startup over 12 months as they scaled from 2 to 15 developers.

**This isn't three separate projects - it's one evolving platform that grew with the business.**

---

## Phase 1: The MVP (Months 1-6, Team: 2→5 developers)

### The Business Need

A productivity startup with 5,000 users managing tasks across web and mobile. Running on two EC2 instances costing $120/month.

**The Problem:**

- **Unpredictable traffic:** 2,000 users during work hours, only 200 at night. Paying for servers running 24/7 even when barely used.
- **Server crashes:** Featured on Twitter, traffic jumped 5x in an hour, servers crashed. 30 minutes downtime. Users couldn't access tasks, angry reviews.
- **Database connection limits:** RDS hitting connection limits during spikes. "Too many connections" errors blocking new requests.
- **Maintenance overhead:** 2-person team spending hours each week patching servers and fixing scaling issues.

**Need:** API that scales automatically, costs less when quiet, doesn't crash during spikes, requires zero server maintenance.

### The Operational Crisis

*"Last week, we deployed broken code to production. Our task creation endpoint went down. We didn't notice for 45 minutes because we have no monitoring - we found out from customer complaints.*

*When we tried to rollback, we spent 2 hours searching our laptops for the last working zip file. We weren't sure which version was good. Total downtime: 3 hours.*

*We're growing from 2 to 5 developers next month. We can't afford another incident like this."*

### What I Built

**[TaskFlow Serverless API](https://github.com/KunnaB/taskflow-serverless-api)**
- RESTful API with 5 Lambda functions (create, read, update, delete, async worker)
- DynamoDB for persistence, SQS for async processing
- API Gateway with Cognito authentication
- Comprehensive error handling and CORS

**[CI/CD Pipeline with Automated Rollback](https://github.com/KunnaB/taskflow-serverless-api)**
- GitHub Actions pipeline (test → staging → quality gate → production)
- 32+ automated tests (unit, integration, smoke)
- Gradual traffic shifting (10% → 50% → 100%)
- Lambda versioning for instant rollback
- CloudWatch monitoring with automated quality gates

### Phase 1 Results

| Metric | Before | After |
|--------|--------|-------|
| Deployment rollback | 3 hours (manual) | 10 seconds (automated) |
| Test coverage | 0 tests | 32+ automated tests |
| Production incidents | Multiple/month | 0 (blocked by quality gate) |

**Tech:** AWS Lambda, DynamoDB, API Gateway, SQS, Cognito, CloudWatch, GitHub Actions, Python

---

## Phase 2: Scaling Infrastructure (Months 7-12, Team: 5→15 developers)

### The New Problem

*"The API and CI/CD are working great - we haven't had a production incident in 6 months. But now we're facing new challenges.*

*We've grown to 15 developers across 3 product teams. Each team needs isolated dev/staging/prod environments. Our platform team spends 8 hours per week manually creating VPCs, configuring subnets, setting up NAT gateways.*

*Teams are waiting 2-3 days for new environments. AWS bills are climbing because teams forget to shut down dev resources. Security is concerned because manual configurations are inconsistent.*

*We need to professionalize our infrastructure before we scale further."*

### What I Built

**[TaskFlow Multi-Environment VPC Infrastructure](https://github.com/KunnaB/taskflow-vpc-infrastructure)**
- Terraform-automated 3-tier VPC architecture (public, app, database tiers)
- Three isolated environments with unique CIDRs (dev: 10.0, staging: 10.1, prod: 10.2)
- Environment-specific high availability (dev: 1 NAT, staging: 2 NATs, prod: 3 NATs)
- VPC Flow Logs for security auditing
- S3 Gateway Endpoints for cost optimization

### Phase 2 Results

| Metric | Before | After |
|--------|--------|-------|
| Environment provisioning | 2-3 days (manual) | 15 minutes (automated) |
| Platform team time | 8 hours/week | ~1 hour/week |
| Infrastructure costs | £144/month (always running) | £0 (provision on-demand) |
| Configuration consistency | Manual (inconsistent) | Terraform (standardized) |

**Tech:** AWS VPC, Terraform, Infrastructure as Code, VPC Flow Logs, CloudWatch

---

## Complete System Architecture
```
┌──────────────────────────────────────────────────────────────────┐
│                     GitHub Actions CI/CD                          │
│   Test → Staging Deploy → Quality Gate → Production Deploy       │
│                    (10 second rollback)                           │
└────────────────────────┬─────────────────────────────────────────┘
                         │ Deploys to ↓
                         │
┌────────────────────────┴─────────────────────────────────────────┐
│              TaskFlow Multi-Environment VPC                       │
│  ┌──────────────┬──────────────┬───────────────┐                │
│  │   Dev VPC    │ Staging VPC  │   Prod VPC    │                │
│  │ 10.0.0.0/16  │ 10.1.0.0/16  │ 10.2.0.0/16   │                │
│  │  1 NAT GW    │  2 NAT GWs   │  3 NAT GWs    │                │
│  │  2 AZs       │  2 AZs       │  3 AZs        │                │
│  └──────┬───────┴──────┬───────┴──────┬────────┘                │
│         │              │              │                          │
│         ↓              ↓              ↓                          │
│  ┌───────────────────────────────────────────────┐              │
│  │        TaskFlow Serverless API                │              │
│  │  Lambda → DynamoDB → SQS → API Gateway        │              │
│  │  + Cognito Auth + CloudWatch Monitoring       │              │
│  └───────────────────────────────────────────────┘              │
└──────────────────────────────────────────────────────────────────┘
```

---

## Key Technical Decisions

### Serverless-First Architecture
**Decision:** Lambda + DynamoDB instead of EC2 + RDS  
**Why:** Eliminate server management, auto-scaling, pay-per-use pricing  
**Trade-off:** Cold starts (acceptable for task management use case)

### GitHub Actions over AWS CodePipeline
**Decision:** GitHub Actions for CI/CD  
**Why:** Faster setup, code already on GitHub, team familiar, free tier  
**Trade-off:** Less AWS-native integration, but simpler for team size

### Environment-Specific HA Strategy
**Decision:** Dev (1 NAT), Staging (2 NATs), Prod (3 NATs)  
**Why:** Balance cost vs availability based on environment criticality  
**Impact:** £144/month savings (dev accepts single point of failure)

### Infrastructure as Code from Day One
**Decision:** Terraform for all VPC infrastructure  
**Why:** Reproducible, version-controlled, self-service  
**Impact:** 99% reduction in provisioning time (2-3 days → 15 min)

### Lambda Versioning for Rollback
**Decision:** Publish new version on every deploy, use aliases for environments  
**Why:** Instant rollback without searching for old code  
**Impact:** 99.9% reduction in rollback time (3 hours → 10 seconds)

---

## Overall Impact

| Business Metric | Result |
|-----------------|--------|
| Team scaling | 2 → 15 developers supported |
| Production incidents | 0 in 6 months (was multiple/month) |
| Environment provisioning | 99% faster (2-3 days → 15 min) |
| Deployment rollback | 99.9% faster (3 hours → 10 seconds) |
| Infrastructure costs | £144/month → £0 (on-demand provisioning) |
| Test coverage | 0 → 32+ automated tests |

---

## Complete Technology Stack

**Infrastructure:** AWS VPC, Subnets, NAT Gateway, Internet Gateway, Route Tables, VPC Endpoints

**Application:** AWS Lambda, DynamoDB, API Gateway, SQS, Cognito

**Automation:** Terraform, GitHub Actions, Infrastructure as Code

**Security:** VPC Flow Logs, IAM, OIDC, Least-Privilege Policies

**Monitoring:** CloudWatch Alarms, CloudWatch Logs, SNS

**Programming:** Python, Bash, YAML, HCL (Terraform)

---

## Repository Links

| Component | Repository | Phase |
|-----------|------------|-------|
| Serverless API + CI/CD | [taskflow-serverless-api](https://github.com/KunnaB/taskflow-serverless-api) | Phase 1 (MVP) |
| Multi-Environment VPC | [taskflow-vpc-infrastructure](https://github.com/KunnaB/taskflow-vpc-infrastructure) | Phase 2 (Scale) |

---

## Author

**Akunna Ndubuisi**  
AWS Certified Solutions Architect  
[LinkedIn](https://linkedin.com/in/akunna-ndubuisi) | [GitHub](https://github.com/KunnaB)

---

*This portfolio demonstrates production-ready cloud architecture with Infrastructure as Code. The VPC infrastructure is not currently deployed to minimize costs but can be provisioned in ~15 minutes with `terraform apply`.*
