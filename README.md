# multicloud-soar-auto-remediation
# Multi-Cloud SOAR Auto-Remediation Engine (AWS & Azure)

An event-driven **Security Orchestration, Automation, and Response (SOAR)** pipeline built for both **AWS** and **Microsoft Azure**. It detects high-risk public network exposures (`0.0.0.0/0`, `::/0`, `Internet`, or `*`) on sensitive ports (SSH `22`, RDP `3389`, MySQL `3306`, PostgreSQL `5432`) within seconds of creation, automatically revokes the non-compliant rule, and dispatches a structured incident alert to Discord/Slack.

---

## Architecture

```mermaid
flowchart LR
    subgraph AWS["AWS Pipeline"]
        A1["EC2 Security Group Change"] --> A2["CloudTrail"]
        A2 --> A3["EventBridge Rule"]
        A3 --> A4["Lambda (Python / Boto3)"]
        A4 -->|Revoke Rule| A1
        A4 -->|Webhook Alert| A5["Discord / Slack"]
    end

    subgraph Azure["Azure Pipeline"]
        B1["NSG Rule Write"] --> B2["Activity Log"]
        B2 --> B3["Event Grid System Topic"]
        B3 --> B4["Azure Functions (Flex Consumption)"]
        B4 -->|Delete Rule| B1
        B4 -->|Webhook Alert| B5["Discord / Slack"]
    end
```

### Multi-Cloud Service Mapping

| Pipeline Role | AWS | Microsoft Azure |
| :--- | :--- | :--- |
| **Control Plane Audit Log** | AWS CloudTrail | Azure Activity Log |
| **Event Router** | Amazon EventBridge | Azure Event Grid |
| **Serverless Compute** | AWS Lambda (Python 3.12) | Azure Functions (Flex Consumption, Python) |
| **Network Firewall** | EC2 Security Group | Network Security Group (NSG) |
| **Permissions Identity** | IAM Execution Role | System-Assigned Managed Identity |

---

## Engineering Decisions & Security Controls

* **Live State Inspection (AWS):** Rather than parsing raw CloudTrail `requestParameters` (which vary between Console, CLI, and Terraform), the Lambda function queries `ec2:DescribeSecurityGroups` to inspect the live rule state before revoking—preventing edge-case parsing failures.
* **Infinite-Loop Prevention:** On AWS, EventBridge filters strictly on `AuthorizeSecurityGroupIngress`, so the remediation action (`RevokeSecurityGroupIngress`) cannot re-trigger itself. On Azure, Event Grid filters on `Resource Write Success` (`securityRules/write`), so deleting the rule cannot cause a recursive loop.
* **Least-Privilege & Zero Hardcoded Secrets:** The AWS Lambda role is scoped strictly to `DescribeSecurityGroups`, `RevokeSecurityGroupIngress`, and CloudWatch Logs. Azure uses a System-Assigned Managed Identity (no stored API keys). Webhook URLs are injected solely via environment variables (`WEBHOOK_URL`).

---

## Repository Structure

```text
├── aws/
│   ├── lambda_function.py       # Python/Boto3 remediation handler
│   ├── iam-policy.json          # Least-privilege execution policy
│   └── eventbridge-pattern.json # CloudTrail event filter
└── azure/
    ├── function_app.py          # Python Event Grid trigger handler
    └── requirements.txt         # Azure SDK dependencies
```

---

## Quick Deployment

### AWS Setup
1. Create an IAM role for Lambda (`SOAR-AutoRemediation-Role`) and attach `aws/iam-policy.json`.
2. Create a Python 3.12 Lambda function using that role, deploy `aws/lambda_function.py`, and set the `WEBHOOK_URL` environment variable.
3. Ensure a CloudTrail management trail is active.
4. Create an EventBridge rule using `aws/eventbridge-pattern.json` targeting your Lambda function.

### Azure Setup
1. Create a resource group (`rg-soar-demo`) and a test NSG (`nsg-soar-target`) in a region allowed by your subscription policy.
2. Create a Python **Function App** on the **Flex Consumption** plan in the same region.
3. Enable **System-assigned Managed Identity** and assign **Network Contributor** on the target resource group.
4. Add `WEBHOOK_URL` in **Settings → Environment variables**.
5. Deploy `azure/function_app.py` and `azure/requirements.txt`, then create an **Event Grid System Topic** subscription filtered on `Resource Write Success` and `data.operationName` containing `Microsoft.Network/networkSecurityGroups/securityRules/write`.

---

## Live Demo
1. Add an inbound rule allowing `SSH (22)` from `0.0.0.0/0` (AWS) or `Any` (Azure).
2. Within ~10–30 seconds, the pipeline automatically removes the rule and posts an alert containing the offending identity, source IP, target firewall, and closed ports.

*(Tip: Replace this line with a screenshot or GIF of your Discord/Slack alert!)*

---

## Future Improvements
- Convert manual console deployments into **Terraform** modules for reproducible Infrastructure-as-Code (IaC).
- Add an **exception tag** (e.g., `SOAR-Exempt: true`) to support approved temporary maintenance windows.
- Integrate with **AWS Security Hub** and **Microsoft Defender for Cloud** for centralized alert aggregation.
