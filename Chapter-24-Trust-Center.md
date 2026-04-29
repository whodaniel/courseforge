# Chapter 24: Trust Center

## Subtitle: Security, Compliance, and Data Governance at Anthropic

---

## 24.1 Overview

Anthropic's Trust Center (trust.anthropic.com) provides comprehensive information about security practices, compliance certifications, data retention policies, and privacy commitments—everything organizations need to evaluate and adopt Claude with confidence.

## 24.2 Security & Compliance Certifications

| Certification | Status | Tier Required |
|--------------|--------|---------------|
| SOC 2 Type II | Certified | All tiers |
| HIPAA-ready | Available | Enterprise |
| FedRAMP | Coming soon | Government |
| ISO 27001 | In progress | — |

## 24.3 Data Retention Policy

| Data Type | Retention Period | After Retention |
|-----------|-----------------|-----------------|
| API data (trust & safety) | 30 days | Permanently deleted |
| Customer content (Team) | Not used for training | Deleted per policy |
| Customer content (Enterprise) | Not used for training | Full retention controls |
| Free/Pro user data | May be used for training | See consumer privacy policy |

### Key Data Commitments

| Commitment | Detail |
|-----------|--------|
| No model training on customer content | Default for Team and Enterprise tiers |
| Zero Data Retention (ZDR) | Available for eligible use cases |
| 30-day API data retention | For trust & safety only, then deleted |
| Customer-controlled retention | Enterprise customers set their own policies |

## 24.4 Compliance by Tier

| Feature | Free/Pro | Team | Enterprise |
|---------|---------|------|-----------|
| SOC 2 Type II | — | Shared | Dedicated |
| HIPAA readiness | No | No | Yes |
| Data training opt-out | No | Yes (default) | Yes (default) |
| Admin controls | No | Basic | Full |
| SSO/SAML | No | Yes | Yes |
| Audit logs | No | Limited | Full |
| Custom retention | No | No | Yes |
| Zero Data Retention | No | No | Available |

## 24.5 Decision Tree: Compliance Requirements

```
What compliance do you need?
├── SOC 2 Type II
│   └── Any tier → Covered under shared certification
├── HIPAA
│   └── Enterprise tier required
│       ├── BAAs available? → Yes, with Enterprise
│       └── PHI processing? → Must use Enterprise + HIPAA config
├── FedRAMP
│   └── Coming soon — track announcements
├── GDPR/Regional
│   └── See Chapter 25 (Regional Compliance)
└── Custom compliance
    └── Enterprise tier + contact Anthropic
```

## 24.6 Security Architecture

| Layer | Protection |
|-------|-----------|
| Infrastructure | Cloud provider security (AWS, GCP) |
| Network | Encryption in transit (TLS 1.3) |
| Data | Encryption at rest (AES-256) |
| Access | Role-based access control (RBAC) |
| Monitoring | Continuous security monitoring |
| Incident response | Documented IR procedures |

## 24.7 Trust Center Resources

| Resource | Location | Purpose |
|----------|----------|---------|
| Security whitepaper | trust.anthropic.com | Detailed security practices |
| Compliance reports | trust.anthropic.com | SOC 2, HIPAA documentation |
| Privacy policy | anthropic.com/privacy | Data handling practices |
| Terms of service | anthropic.com/terms | Usage terms and conditions |
| Status page | status.anthropic.com | Service availability |

## 24.8 Zero Data Retention (ZDR)

| Property | Detail |
|----------|--------|
| Availability | Enterprise tier, eligible use cases |
| What it does | Anthropic retains no customer data after processing |
| Use cases | Highly regulated industries, sensitive data processing |
| How to enable | Contact Anthropic for ZDR configuration |

## 24.9 Data Flow Architecture

```
Customer data → API request
       │
       ▼
  Processing (in-memory only)
       │
       ├── Team/Enterprise: Not stored, not used for training
       ├── API logs: Retained 30 days (trust & safety), then deleted
       └── ZDR enabled: No retention whatsoever
```

## 24.10 Enterprise Security Checklist

| Item | Required For | Status |
|------|-------------|--------|
| BAA signed | HIPAA | Must complete before PHI processing |
| SSO configured | Team/Enterprise | SAML 2.0 integration |
| Admin controls set | Enterprise | User/group permissions |
| Data retention policy | Enterprise | Custom retention configuration |
| Audit logging enabled | Enterprise | API and platform activity |
| IP allowlisting | Enterprise | Network-level access control |
| API key rotation | All tiers | Regular rotation schedule |

---

## Workbook

### EXERCISE
Visit trust.anthropic.com and review the SOC 2 Type II report. Document 3 key findings relevant to your organization's security requirements.

### PLAN
Create a compliance onboarding checklist for your organization. Include: required certifications, data handling requirements, tier needed, and steps to complete setup.

### DECISION
Your healthcare startup needs to process patient data with Claude. What tier, configurations, and agreements do you need? Map out the full compliance pathway.

### ACTION ITEM
Download and review the security whitepaper from the Trust Center. Identify any gaps between Anthropic's security posture and your organization's requirements.

### CHECKLIST
- [ ] Trust Center reviewed for relevant certifications
- [ ] Compliance tier selected based on requirements
- [ ] BAA executed if processing PHI
- [ ] SSO/SAML configured for Team/Enterprise
- [ ] Data retention policy configured
- [ ] Audit logging enabled
