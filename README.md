# Terraform AI AIOps Reviewer

**An AI-assisted DevSecOps and FinOps platform for reviewing, approving, applying, and monitoring Terraform infrastructure changes on AWS.**

<p>
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white">
  <img alt="Ollama" src="https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
</p>

---

## Overview

The **AI-Powered Terraform Reviewer** adds an intelligent review layer to a Terraform CI/CD pipeline. When infrastructure is changed, the system combines:

- Terraform formatting and validation
- AWS infrastructure planning
- TFLint code-quality checks
- Checkov security and compliance checks
- Optional Infracost cost estimation
- Local Ollama-based AI analysis
- GitHub pull request comments
- Slack notifications
- GitHub Environment approval for production
- Scheduled Terraform drift detection

The AI does not replace policy or infrastructure tools. It converts technical results into clear findings and human-readable recommendations while automation remains the final control mechanism.

> **Terraform remains the source of truth. GitHub Actions provides automation. Security tools enforce checks. Humans approve production changes.**

---

## Architecture

```mermaid
flowchart LR
    Developer["Developer / Student"] --> PR["Pull Request"]
    PR --> GHA["GitHub Actions"]

    GHA --> Runner["Self-Hosted GitHub Runner<br/>Amazon EC2"]
    Runner --> TF["Terraform"]
    TF --> AWS["AWS Infrastructure"]
    TF --> State["S3 Remote State"]

    GHA --> TFLint["TFLint"]
    GHA --> Checkov["Checkov"]
    GHA --> Infracost["Infracost"]
    GHA --> Ollama["Ollama + llama3.2"]

    TFLint --> Review["AI Infrastructure Review"]
    Checkov --> Review
    Infracost --> Review
    TF --> Review

    Review --> PRComment["Pull Request Comment"]
    Review --> Slack["Slack Notification"]
    GHA --> Approval["Production Environment Approval"]
    Approval --> Apply["Terraform Apply"]
    Apply --> AWS

    Schedule["Scheduled Workflow"] --> Drift["Terraform Drift Plan"]
    Drift --> Slack
```

![Project Architecture](architecture.png)

---

## Key Features

- **AI-assisted Terraform review** using a local Ollama model
- **Shift-left security** with Checkov and TFLint
- **FinOps visibility** through optional Infracost reporting
- **Pull request automation** with formatted AI review comments
- **Team notifications** through Slack
- **Environment separation** for development and production
- **Remote Terraform state** in Amazon S3
- **Protected production deployments** with required approvals
- **Scheduled drift detection** for manual AWS changes
- **Controlled infrastructure destruction** through a separate approved workflow
- **Self-hosted execution** for local LLM and AWS runner access

---

## Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Infrastructure | Terraform | Provision and manage AWS resources |
| Cloud | Amazon Web Services | Infrastructure runtime and remote state storage |
| CI/CD | GitHub Actions | Automate validation, review, approval, and deployment |
| Runner | EC2 Self-Hosted Runner | Run Ollama and private CI/CD workloads |
| AI | Ollama | Serve an open-source LLM locally |
| Model | llama3.2:3b | Analyze plans and generate review reports |
| Code quality | TFLint | Detect Terraform and AWS provider issues |
| Security | Checkov | Detect misconfigurations and compliance violations |
| Cost | Infracost | Estimate infrastructure cost impact |
| Automation | Python | Call Ollama, collect reports, and send notifications |
| Notifications | Slack Incoming Webhooks | Send review and drift alerts |
| State | Amazon S3 | Store environment-specific Terraform state |

---

## Repository Structure

```text
terraform-ai-reviewer/
├── .github/
│   └── workflows/
│       ├── terraform-pr-review.yml
│       ├── terraform-prod-apply.yml
│       ├── terraform-drift-detection.yml
│       └── terraform-destroy.yml
├── ai/
│   ├── ai_review.py
│   └── slack_send.py
├── envs/
│   ├── dev.tfvars
│   └── prod.tfvars
├── backend.tf
├── backend-dev.hcl
├── backend-prod.hcl
├── provider.tf
├── variables.tf
├── main.tf
├── outputs.tf
├── .tflint.hcl
├── .checkov.yml
└── .gitignore
```

> The checked-in project currently contains comprehensive setup and implementation documentation. Terraform and workflow files described in the structure should be created according to the step-by-step guide in [`Terraform with AI Project.txt`](Terraform%20with%20AI%20Project.txt).

---

## CI/CD Workflows

### 1. Pull Request Review

The pull request workflow:

1. Initializes the environment-specific S3 backend
2. Checks Terraform formatting
3. Validates the Terraform configuration
4. Runs TFLint
5. Runs Checkov
6. Generates a Terraform plan
7. Generates an optional Infracost report
8. Sends all evidence to Ollama
9. Posts the AI summary on the pull request
10. Sends the same report to Slack

TFLint or Checkov findings are configured to fail the pipeline when issues are detected.

### 2. Production Apply

The production workflow is manually triggered and requires approval through a GitHub `production` environment.

It initializes the production backend, creates a saved plan, displays the plan, waits for human approval, and applies the approved plan.

### 3. Drift Detection

The drift workflow runs on a schedule or manually. It uses:

```bash
terraform plan -detailed-exitcode
```

- Exit code `0`: no drift
- Exit code `1`: planning error
- Exit code `2`: drift detected

A Slack alert is sent only when Terraform detects drift.

### 4. Infrastructure Destroy

The destroy workflow requires explicit workflow input and environment approval. It creates a destroy plan and applies it only after the selected environment's protection rules are satisfied.

---

## Infrastructure Created

The Terraform configuration provisions an AWS network foundation:

- VPC
- Public or application subnet
- Internet gateway
- Route table and route-table association
- Default security group
- Web/application security group
- Network interface
- Terraform outputs for VPC, subnet, security group, and network interface IDs

The development and production environments use separate variable files and separate S3 state keys.

---

## Prerequisites

- Amazon EC2 instance running Amazon Linux 2023
- Minimum **16 GB RAM** for the Ollama model
- Approximately **50 GB storage**
- Administrative IAM access for initial setup or a least-privilege AWS role
- GitHub repository with Actions enabled
- Python 3 and pip
- Terraform 1.5 or later
- Ollama
- Slack Incoming Webhook
- Optional Infracost API key

---

## Quick Start

### 1. Configure AWS and the Runner

Launch an Amazon Linux EC2 instance, attach an appropriate IAM role, and install Git, Python, Terraform, Ollama, and the GitHub Actions self-hosted runner.

```bash
sudo dnf update -y
sudo dnf install -y git unzip python3 python3-pip
```

### 2. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
sudo systemctl enable ollama
sudo systemctl start ollama

ollama pull llama3.2:3b
ollama run llama3.2:3b
```

### 3. Configure an S3 Backend

Create a private, versioned S3 bucket for Terraform state. State locking can use Terraform's native S3 lock-file behavior.

Example backend configuration:

```hcl
bucket       = "your-terraform-state-bucket"
key          = "terraform-aiops/prod/terraform.tfstate"
region       = "ap-south-1"
encrypt      = true
use_lockfile = true
```

### 4. Configure GitHub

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
| `SLACK_WEBHOOK_URL` | Send infrastructure reports to Slack |
| `INFRACOST_API_KEY` | Enable optional cost estimation |

### 5. Initialize and Test Locally

```bash
terraform init -backend-config=backend-prod.hcl
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=envs/prod.tfvars -out=tfplan
terraform show -no-color tfplan > tfplan.txt

python3 ai/ai_review.py > ai-report.txt
cat ai-report.txt
```

Test Slack separately:

```bash
export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/your/webhook/path"
python3 ai/slack_send.py
```

---

## Security and Production Guidelines

- Do not commit AWS credentials or Slack webhook URLs.
- Prefer an EC2 IAM role over static AWS access keys.
- Restrict SSH and HTTP access to known public IP addresses.
- Do not use `0.0.0.0/0` for administrative access outside a controlled demo.
- Store state in a private, versioned S3 bucket.
- Enable state encryption and access logging for real environments.
- Require at least one reviewer for the production GitHub Environment.
- Keep `terraform apply` separate from pull request validation.
- Review TFLint, Checkov, Infracost, and AI findings before approval.
- Use the destroy workflow only with explicit authorization.

---

## Screenshots

### EC2 Runner

![EC2 instance](Screenshoots/ec2-instance.png)

### Ollama

![Ollama model](Screenshoots/ollama-model.png)

### GitHub Actions Runner

![GitHub Actions runner](Screenshoots/github-actions-runner.png)

### S3 State Bucket

![S3 bucket](Screenshoots/s3-bucket.png)

### Slack Alert

![Slack message](Screenshoots/slack-message.png)

### Project Structure

![Project structure](Screenshoots/file-stracture.png)

---

## Testing the Complete Workflow

1. Open a pull request containing an infrastructure change.
2. Verify Terraform init, format, validation, and plan steps succeed or report issues.
3. Review TFLint and Checkov output.
4. Check the AI review comment on the pull request.
5. Verify the Slack notification.
6. Merge only after review.
7. Run `Terraform Production Apply`.
8. Approve the deployment in the production environment.
9. Verify the resources in AWS.
10. Manually modify a resource or tag to test drift detection.
11. Run `Terraform Drift Detection` and confirm that an alert is sent.

---

## Learning Outcomes

This project demonstrates:

- Terraform infrastructure-as-code practices
- AWS network fundamentals
- Remote state management
- GitHub Actions automation
- Self-hosted runner administration
- Local LLM deployment with Ollama
- AI-assisted operational reporting
- DevSecOps security checks
- FinOps cost-awareness
- Production approval workflows
- Infrastructure drift detection
- Safe infrastructure destruction

---

## Detailed Guide

For complete EC2 setup commands, Terraform files, Python scripts, GitHub workflows, production configuration, testing steps, troubleshooting, and AWS cleanup instructions, see:

- [`Terraform with AI Project.txt`](Terraform%20with%20AI%20Project.txt)
- [`Architecture diagram`](architecture.png)

---

## License

This project is available under the [MIT License](LICENSE).

---

<p align="center">
  Built for practical learning in Terraform, AWS, DevSecOps, FinOps, GitHub Actions, and AIOps.
</p>
