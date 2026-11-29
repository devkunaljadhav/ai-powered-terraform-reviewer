# AI-Powered Terraform Reviewer

<div align="center">

**A production-inspired AIOps pipeline for safer Terraform deployments on AWS**

[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900)](https://aws.amazon.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)](https://ollama.com/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

<br />

`Terraform` · `AWS` · `GitHub Actions` · `Ollama` · `DevSecOps` · `FinOps` · `AIOps`

</div>

---

## About the Project

**AI-Powered Terraform Reviewer** demonstrates an end-to-end infrastructure review pipeline that helps teams make Terraform changes with greater confidence.

It combines infrastructure-as-code, CI/CD automation, local AI analysis, security scanning, cost estimation, team notifications, protected deployments, and drift detection in one practical learning project.

> Terraform remains the source of truth. Automation performs the checks. AI explains the evidence. Humans approve production changes.

---

## Key Features

| Capability | What it delivers |
|---|---|
| **AI-assisted review** | Uses a local Ollama model to summarize Terraform plans and identify risks |
| **Shift-left security** | Runs TFLint and Checkov before infrastructure is applied |
| **FinOps visibility** | Uses Infracost to estimate cost impact when configured |
| **Pull request automation** | Posts formatted review findings directly on pull requests |
| **Slack reporting** | Sends review and drift notifications to the DevOps team |
| **Remote state** | Stores environment-specific state securely in Amazon S3 |
| **Protected apply** | Requires GitHub Environment approval before production changes |
| **Drift detection** | Checks for manual AWS changes outside Terraform |
| **Controlled destroy** | Separates infrastructure destruction behind explicit workflow approval |
| **Private AI execution** | Runs the LLM locally on a self-hosted EC2 runner |

---

## Architecture

```mermaid
flowchart LR
    DEV[Developer] -->|Terraform change| PR[Pull Request]
    PR --> GHA[GitHub Actions]
    GHA --> RUNNER[Self-hosted EC2 Runner]

    RUNNER --> TF[Terraform]
    RUNNER --> TL[TFLint]
    RUNNER --> CK[Checkov]
    RUNNER --> IC[Infracost]

    TF --> S3[(S3 Remote State)]
    TF --> AWS[(AWS Infrastructure)]

    TF --> AI[Ollama + llama3.2]
    TL --> AI
    CK --> AI
    IC --> AI

    AI --> PRC[Pull Request Comment]
    AI --> SL[Slack Notification]
    GHA --> ENV[GitHub Environment Approval]
    ENV -->|Approved| APPLY[Terraform Apply]
    APPLY --> AWS

    SCHED[Scheduled Workflow] --> DRIFT[Terraform Drift Plan]
    DRIFT --> SL
```

<p align="center">
  <img src="architecture.png" alt="AI-Powered Terraform Reviewer architecture" width="850">
</p>

---

## Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Infrastructure as Code | Terraform | Provisions and updates AWS resources |
| Cloud Platform | Amazon Web Services | Runs infrastructure and stores remote state |
| CI/CD | GitHub Actions | Automates validation, review, apply, and drift checks |
| Compute | Amazon EC2 | Hosts the self-hosted runner and Ollama |
| AI Engine | Ollama | Serves an open-source local language model |
| Model | `llama3.2:3b` | Converts technical findings into readable recommendations |
| Automation | Python | Processes reports and sends Slack notifications |
| Code Quality | TFLint | Detects Terraform and AWS provider issues |
| Security | Checkov | Identifies misconfigurations and policy violations |
| Cost Analysis | Infracost | Estimates infrastructure cost impact |
| State Storage | Amazon S3 | Stores environment-specific Terraform state |
| Notifications | Slack Webhooks | Sends operational reports and alerts |

---

## CI/CD Workflows

### 1. Pull Request Review

The pull request workflow validates changes before they reach AWS:

1. Initializes the selected Terraform backend
2. Runs Terraform format and validation checks
3. Executes TFLint
4. Executes Checkov
5. Generates a Terraform plan
6. Generates an optional Infracost report
7. Sends collected evidence to the local Ollama model
8. Posts the AI-generated review on the pull request
9. Sends a Slack notification

### 2. Production Apply

The production apply workflow is triggered manually and protected with a GitHub `production` environment:

```text
Generate plan --> Human approval --> Terraform apply
```

The saved Terraform plan is reviewed before approval, preventing unreviewed changes from being applied to production.

### 3. Drift Detection

A scheduled or manual workflow runs:

```bash
terraform plan -detailed-exitcode
```

| Exit Code | Meaning |
|---:|---|
| `0` | No drift detected |
| `1` | Terraform or backend error |
| `2` | Infrastructure drift detected |

### 4. Infrastructure Destroy

The destroy workflow requires explicit user input and environment approval. It creates a destroy plan first and applies it only after approval.

---

## Infrastructure Coverage

The Terraform implementation covered by this guide can provision an AWS network foundation, including:

- AWS VPC
- Public subnet
- Internet gateway
- Route table and route-table association
- Network interface
- Default and application security groups
- Environment and project resource tags
- Terraform outputs for created resource IDs

Development and production configurations use separate variable files and separate S3 state keys.

---

## Repository Contents

```text
ai-powered-terraform-reviewer/
├── README.md
├── LICENSE
├── architecture.png
├── Terraform with AI Project.txt
├── Terraform with AI Project -[FULL].txt
└── Screenshoots/
    ├── ec2-instance.png
    ├── file-stracture.png
    ├── github-actions-runner.png
    ├── ollama-model.png
    ├── s3-bucket.png
    └── slack-message.png
```

The two text guides contain the complete EC2 setup, Terraform configuration, Python automation, GitHub Actions workflows, testing instructions, and cleanup steps.

---

## Prerequisites

### Required

- AWS account
- Amazon EC2 instance running Amazon Linux 2023
- **16 GB RAM or more** for `llama3.2:3b`
- **50 GB storage or more**
- GitHub repository with Actions enabled
- Git, Python 3, pip, and AWS CLI v2
- Terraform 1.5 or later
- Ollama
- Private, versioned Amazon S3 bucket
- Slack Incoming Webhook

### Recommended

- EC2 IAM role for AWS authentication
- Restricted SSH access to a trusted public IP
- Infracost account and API key
- Required reviewers on the GitHub `production` environment

---

## Quick Start

### 1. Prepare the EC2 Runner

Launch an Amazon Linux 2023 EC2 instance with 16 GB RAM or more, attach an appropriate IAM role, and install dependencies:

```bash
sudo dnf update -y
sudo dnf install -y git unzip python3 python3-pip
```

Register the instance as a GitHub Actions self-hosted runner from:

```text
Repository > Settings > Actions > Runners > New self-hosted runner
```

### 2. Install Terraform

```bash
sudo yum-config-manager --add-repo \
  https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo

sudo dnf install terraform -y
terraform version
```

### 3. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh

sudo systemctl enable ollama
sudo systemctl start ollama

ollama pull llama3.2:3b
ollama run llama3.2:3b
```

Ollama runs locally by default at:

```text
http://localhost:11434
```

### 4. Configure Terraform State

Create a private and versioned S3 bucket. Example backend configuration:

```hcl
bucket       = "your-terraform-state-bucket"
key          = "terraform-aiops/prod/terraform.tfstate"
region       = "ap-south-1"
encrypt      = true
use_lockfile = true
```

Use separate state keys for development and production.

### 5. Configure GitHub

Add repository variables:

| Variable | Example |
|---|---|
| `TF_ENV` | `prod` |
| `OLLAMA_MODEL` | `llama3.2:3b` |
| `OLLAMA_BASE_URL` | `http://localhost:11434/v1` |
| `PYTHON_BIN` | `python3` |

Add repository secrets:

| Secret | Purpose |
|---|---|
| `SLACK_WEBHOOK_URL` | Sends review and drift notifications |
| `INFRACOST_API_KEY` | Enables optional cost estimation |

Create a GitHub Environment named `production` and add at least one required reviewer.

### 6. Run the Full Workflow

1. Create or update Terraform configuration.
2. Open a pull request.
3. Review Terraform, TFLint, Checkov, and Infracost output.
4. Review the AI comment and Slack message.
5. Merge the approved pull request.
6. Run the production apply workflow.
7. Approve it through the `production` GitHub Environment.
8. Verify resources in AWS.
9. Run drift detection after making a manual AWS change.

---

## Security Notes

- Never commit AWS credentials, Slack webhook URLs, Terraform state, or generated plan files.
- Prefer a scoped EC2 IAM role over long-lived AWS access keys.
- Restrict SSH and administrative access to a trusted IP address.
- Do not use `0.0.0.0/0` for SSH in a real environment.
- Enable S3 encryption, versioning, access logging, and least-privilege access for state.
- Keep pull request validation separate from production apply.
- Treat AI output as decision support, not an approval mechanism.
- Require human review and environment protection for infrastructure changes.
- Use the destroy workflow only with explicit authorization.

---

## Implementation and Testing Guide

For complete commands and implementation details, use:

- [Terraform with AI Project.txt](<Terraform%20with%20AI%20Project.txt>)
- [Terraform with AI Project - FULL.txt](<Terraform%20with%20AI%20Project%20-%5BFULL%5D.txt>)

---

## Screenshots

<p align="center">
  <img src="Screenshoots/ec2-instance.png" alt="EC2 runner setup" width="800">
</p>

<p align="center">
  <img src="Screenshoots/ollama-model.png" alt="Ollama model setup" width="800">
</p>

<p align="center">
  <img src="Screenshoots/github-actions-runner.png" alt="GitHub Actions self-hosted runner" width="800">
</p>

<p align="center">
  <img src="Screenshoots/s3-bucket.png" alt="Amazon S3 Terraform state bucket" width="800">
</p>

<p align="center">
  <img src="Screenshoots/slack-message.png" alt="Slack infrastructure alert" width="800">
</p>

<p align="center">
  <img src="Screenshoots/file-stracture.png" alt="Project file structure" width="800">
</p>

---

## Learning Outcomes

After implementing this project, you gain practical experience with:

- Terraform infrastructure-as-code
- AWS networking fundamentals
- Remote Terraform state management
- GitHub Actions CI/CD
- Self-hosted runner administration
- Local LLM deployment with Ollama
- AI-assisted operational reporting
- DevSecOps security automation
- FinOps cost awareness
- Production approval workflows
- Infrastructure drift detection
- Safe cleanup and infrastructure destruction

---

## Author

**Kunal Jadhav**

- Portfolio: [kunalcloud.shop](https://kunalcloud.shop/)
- GitHub: [@devkunaljadhav](https://github.com/devkunaljadhav)
- LinkedIn: [Kunal Jadhav](https://www.linkedin.com/in/devkunaljadhav)
- Email: [kunaljadhav1625@gmail.com](mailto:kunaljadhav1625@gmail.com)

---

## License

This project is licensed under the **MIT License**.

See [LICENSE](LICENSE) for the complete license text.
