# AWS Multi-Account Landing Zone

[![Terraform](https://img.shields.io/badge/Terraform-1.7+-purple?logo=terraform)](https://www.terraform.io/)
[![AWS](https://img.shields.io/badge/AWS-Multi--Account-orange?logo=amazonaws)](https://aws.amazon.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> Enterprise-grade AWS multi-account landing zone built with Terraform, AWS Control Tower, AWS Organizations, and Service Control Policies (SCPs). Implements AWS Security Reference Architecture with automated account vending, centralized logging, and SSO.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                      AWS ORGANIZATIONS                          │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │  Management │  │  Log Archive │  │   Audit / Security     │ │
│  │   Account   │  │   Account    │  │      Account           │ │
│  └──────┬──────┘  └──────────────┘  └────────────────────────┘ │
│         │                                                        │
│  ┌──────▼─────────────────────────────────────────────────────┐ │
│  │               ORGANIZATIONAL UNITS (OUs)                   │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────────┐  │ │
│  │  │ Workload │ │ Sandbox  │ │ Security │ │ Networking  │  │ │
│  │  │   Dev    │ │   OU     │ │   OU     │ │     OU      │  │ │
│  │  └──────────┘ └──────────┘ └──────────┘ └─────────────┘  │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  CENTRALIZED SERVICES                                    │   │
│  │  AWS SSO │ CloudTrail │ Config │ GuardDuty │ SecurityHub │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Features

- **Account Vending Machine** – Automated AWS account creation via Terraform + AWS Organizations API
- **Service Control Policies (SCPs)** – Preventive guardrails across all OUs (deny root usage, enforce MFA, restrict regions)
- **Centralized Logging** – S3-based log archive account for CloudTrail, Config, VPC Flow Logs, and S3 access logs
- **Identity Federation** – AWS IAM Identity Center (SSO) with AD / SAML 2.0 integration and permission sets
- **Networking Hub** – Transit Gateway with centralized egress, VPC peering and shared DNS
- **Security Baseline** – AWS SecurityHub, GuardDuty, Config Rules, Inspector v2 enabled org-wide
- **Cost Governance** – AWS Budgets, Cost Anomaly Detection, and tag policy enforcement
- **Baseline Terraform Modules** – Reusable modules for VPC, IAM, KMS, S3 with encryption defaults

---

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Terraform | >= 1.7 | Infrastructure provisioning |
| AWS CLI | >= 2.15 | AWS authentication |
| Python | >= 3.11 | Helper scripts |
| jq | >= 1.6 | JSON processing |

- AWS Management Account with administrative access
- AWS Organizations already enabled
- Route 53 hosted zone for DNS delegation

---

## Repository Structure

```
aws-multi-account-landing-zone/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
├── .pre-commit-config.yaml
│
├── terraform/
│   ├── modules/
│   │   ├── account-vending/        # Account factory module
│   │   ├── networking/             # Transit Gateway & VPC
│   │   ├── security-baseline/      # GuardDuty, SecurityHub, Config
│   │   ├── iam-identity-center/    # SSO & Permission Sets
│   │   ├── logging/                # Centralized log archive
│   │   └── budget/                 # Cost controls & budgets
│   │
│   ├── environments/
│   │   ├── management/             # Root/management account config
│   │   ├── log-archive/            # Log archive account config
│   │   ├── security/               # Security tooling account
│   │   └── workload-dev/           # Sample workload account
│   │
│   └── global/
│       ├── organizations/          # OU and SCP definitions
│       ├── scp-policies/           # JSON SCP documents
│       └── tag-policies/           # Tag policy definitions
│
├── scripts/
│   ├── bootstrap.sh                # Bootstrap management account
│   ├── account-vend.py             # Account vending CLI
│   └── validate-scps.py            # SCP validation helper
│
├── .github/
│   └── workflows/
│       ├── terraform-plan.yml      # PR plan workflow
│       ├── terraform-apply.yml     # Main branch apply
│       └── security-scan.yml       # Checkov + tfsec
│
└── docs/
    ├── architecture.md
    ├── account-vending.md
    ├── scp-reference.md
    └── runbooks/
```

---

## Quick Start

### 1. Bootstrap the Management Account

```bash
# Clone the repository
git clone https://github.com/bharats487/aws-multi-account-landing-zone.git
cd aws-multi-account-landing-zone

# Configure AWS credentials (management account)
export AWS_PROFILE=management-admin

# Bootstrap Terraform state backend
bash scripts/bootstrap.sh

# Initialize Terraform
cd terraform/global/organizations
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

### 2. Vend a New AWS Account

```bash
# Vend a new workload account
python scripts/account-vend.py \
  --account-name "team-alpha-dev" \
  --email "aws-team-alpha-dev@company.com" \
  --ou "Workloads-Dev" \
  --cost-center "ENG-001"
```

### 3. Apply Security Baseline

```bash
cd terraform/modules/security-baseline
terraform init
terraform apply -var="target_account_id=123456789012"
```

---

## Service Control Policies (SCPs)

| Policy | Description | Applied To |
|--------|-------------|------------|
| `deny-root-usage` | Blocks all root account actions | All OUs |
| `require-mfa` | Enforces MFA for console access | All OUs |
| `restrict-regions` | Limits resources to approved regions | Workload OUs |
| `deny-unencrypted-s3` | Blocks non-encrypted S3 object writes | All OUs |
| `restrict-ec2-instance-types` | Prevents large instance types in dev | Sandbox OU |
| `deny-public-s3-buckets` | Blocks public S3 bucket creation | All OUs |

---

## CI/CD Pipeline

```
PR Opened
    │
    ▼
┌─────────────────────┐
│  terraform fmt       │  → Enforce formatting
│  terraform validate  │  → Syntax check
│  tfsec              │  → Security scan
│  checkov            │  → Compliance scan
│  terraform plan     │  → Preview changes
└─────────────────────┘
    │ (PR Merged to main)
    ▼
┌─────────────────────┐
│  terraform apply    │  → Apply changes
│  notify Slack       │  → Deployment notification
└─────────────────────┘
```

---

## Security Controls

- All S3 buckets encrypted with customer-managed KMS keys
- CloudTrail enabled in all regions with log file integrity validation
- AWS Config rules for CIS AWS Foundations Benchmark
- GuardDuty with S3 and EKS threat intelligence enabled
- SNS alerting for all high-severity findings

---

## GitHub CLI — Create & Upload

```bash
# Create the repository
gh repo create aws-multi-account-landing-zone \
  --public \
  --description "Enterprise AWS multi-account landing zone with Terraform, SCPs, SSO, and centralized security baseline"

# Set GitHub topics
gh repo edit bharats487/aws-multi-account-landing-zone \
  --add-topic aws \
  --add-topic terraform \
  --add-topic landing-zone \
  --add-topic aws-organizations \
  --add-topic cloud-security \
  --add-topic devops \
  --add-topic infrastructure-as-code \
  --add-topic scp

# Push code
git init && git checkout -b main
git add . && git commit -m "feat: initial AWS landing zone scaffold"
git remote add origin https://github.com/bharats487/aws-multi-account-landing-zone.git
git push -u origin main
```

---

## License

MIT License — see [LICENSE](LICENSE)
