# Chapter 35: Microsoft Foundry

## Subtitle: Claude Models on Azure with Enterprise Procurement

---

## 35.1 Overview

Microsoft Foundry provides access to Claude models through the Azure ecosystem, offering enterprise procurement via Azure, consistent pricing with the direct API, and integration with Azure's compliance and infrastructure stack.

## 35.2 Available Models

| Model | Foundry Model ID | Context Window | Best For |
|-------|-----------------|----------------|----------|
| Claude Opus 4.7 | Available via Foundry | 200K tokens | Complex reasoning |
| Claude Sonnet 4.6 | Available via Foundry | 200K tokens | Balanced performance |
| Claude Haiku 4.5 | Available via Foundry | 200K tokens | Speed, cost efficiency |

## 35.3 Key Features

| Feature | Detail |
|---------|--------|
| Pricing | Same as direct Anthropic API |
| Capabilities | Same model capabilities as direct API |
| Procurement | Enterprise procurement through Azure |
| Authentication | Azure Active Directory (Entra ID) |
| Compliance | Azure compliance framework |

## 35.4 Azure Integration Benefits

| Benefit | Description |
|---------|-------------|
| Existing Azure spend | Claude usage counts toward Azure commitments |
| Enterprise procurement | Use existing Microsoft agreements and purchasing |
| Azure AD integration | Entra ID for identity and access management |
| Azure compliance | Inherits Azure's compliance certifications |
| Private endpoints | Azure Private Link for network isolation |
| Azure Monitor | Integrated logging and metrics |

## 35.5 Decision Tree: Foundry vs. Other Platforms

```
Should you use Microsoft Foundry?
├── Existing Azure infrastructure?
│   ├── YES → Foundry likely optimal
│   │   ├── Need EU residency? → Azure EU regions
│   │   ├── Need US residency? → Azure US regions
│   │   └── No residency needs? → Default routing
│   └── NO → Compare with direct API or other platforms
├── Microsoft Enterprise Agreement?
│   └── YES → Foundry leverages existing commitment
├── Need Azure AD/Entra ID?
│   └── YES → Foundry integrates natively
└── Cost comparison
    ├── Azure committed spend? → Foundry counts toward it
    └── No Azure commitment → Compare all platform options
```

## 35.6 Platform Comparison: Foundry vs. Bedrock vs. Vertex AI vs. Direct

| Feature | Foundry | Bedrock | Vertex AI | Direct API |
|---------|---------|---------|-----------|-----------|
| Cloud platform | Azure | AWS | GCP | Agnostic |
| Authentication | Entra ID | AWS IAM | Google IAM | API key |
| Regional endpoints | Azure regions | AWS regions | GCP regions | US-only flag |
| Enterprise procurement | Azure EA | AWS EDP | GCP CUD | Anthropic directly |
| Pricing | Same as API | Same as API | Same as API | Standard |
| Compliance | Azure framework | AWS framework | GCP framework | Anthropic certs |
| Private connectivity | Private Link | VPC endpoints | Private Service Connect | N/A |
| Model parity | Same | Same | Same | Same |

## 35.7 Integration with Azure Services

| Azure Service | Integration Pattern |
|---------------|-------------------|
| Azure Functions | Serverless Claude invocation |
| Azure Kubernetes Service | Containerized AI workloads |
| Azure Logic Apps | Workflow orchestration with Claude |
| Azure Blob Storage | Document storage and processing |
| Azure Monitor | Logging and metrics |
| Azure Key Vault | Credential and secret management |
| Azure API Management | Rate limiting and API gateway |
| Microsoft Entra ID | Identity and access management |

## 35.8 Regional Deployment

| Azure Region | Geography | Data Residency |
|-------------|-----------|----------------|
| East US | Virginia, US | US |
| West US 2 | Washington, US | US |
| West Europe | Netherlands | EU |
| North Europe | Ireland | EU |
| East Asia | Hong Kong | Asia |
| Southeast Asia | Singapore | Asia Pacific |

## 35.9 Authentication Setup

| Step | Action | Detail |
|------|--------|--------|
| 1 | Create Entra ID app registration | Azure Portal → App Registrations → New |
| 2 | Configure API permissions | Add Claude/Foundry permissions |
| 3 | Create client secret | Certificates & Secrets → New client secret |
| 4 | Assign to service principal | Enterprise Applications → Assign |
| 5 | Configure Foundry endpoint | Set endpoint URL with app credentials |
| 6 | Test authentication | Verify token acquisition and API call |

### Example: Foundry Authentication

```python
from azure.identity import DefaultAzureCredential
from anthropic import Anthropic

credential = DefaultAzureCredential()
token = credential.get_token("https://foundry.anthropic.com/.default")

client = Anthropic(
    base_url="https://foundry.anthropic.com",
    auth_token=token.token
)

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello from Azure!"}]
)
```

## 35.10 Best Practices

| Practice | Detail |
|----------|--------|
| Use Entra ID | Leverage Azure AD for production authentication |
| Private endpoints | Use Azure Private Link for network isolation |
| Monitor costs | Track usage through Azure Cost Management |
| Set quotas | Configure rate limits via Azure API Management |
| Leverage EA pricing | Use Microsoft Enterprise Agreement for committed spend |
| Pin deployments | Use specific model versions for reproducibility |

---

## Workbook

### EXERCISE
Compare the authentication workflow for Claude on Foundry (Entra ID) vs. direct API (API key). Document: steps to set up each, security implications, and which is better for your organization.

### PLAN
Design your Azure-based Claude deployment. Define: (1) Azure region selection, (2) Authentication method, (3) Integration with existing Azure services, (4) Cost management through Azure Cost Management.

### DECISION
Your organization has a $1M/year Microsoft Enterprise Agreement. Should you use Foundry for Claude, or go direct? Calculate the financial impact considering EA commitment utilization.

### CHECKLIST
- [ ] Azure subscription with Foundry access enabled
- [ ] Claude model access configured
- [ ] Entra ID authentication set up
- [ ] Regional deployment selected based on compliance needs
- [ ] Azure Monitor configured for logging
- [ ] Cost Management alerts configured
