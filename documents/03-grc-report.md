GRC Risk Assessment Report – SunState Transportation Services (STS)
1. Introduction

SunState Transportation Services (STS) processes toll transactions, manages customer accounts, and routes payments. Because STS handles PII, financial data, and operational infrastructure, a cybersecurity assessment was conducted to evaluate control maturity and identify key risks.

2. Scope & Methodology
Scope Areas Reviewed

Identity & Access Management

Endpoint Security

Network Security

Vendor & Third-Party Risk

Logging & Monitoring

Methodology

Interviews with IT leadership (fictional)

Review of existing controls

Mapping to NIST CSF 2.0, ISO 27001:2022

Risk scoring using 1–5 likelihood/impact

Risk register creation

Prioritized recommendations

3. Current Security Posture

STS maintains foundational controls (AD accounts, VPN MFA, firewall rules), but visibility, access governance, vendor risk, and segmentation remain underdeveloped.

4. Key Risks Identified

Summaries:

IAM Weaknesses

Internal applications rely on password-only authentication

Stale accounts remain active

Endpoint & Network Gaps

Patch delays (30–60 days)

Flat network allows lateral movement

Monitoring & Response

Logs stored but never analyzed

No formal incident response plan

Vendor Weaknesses

No vendor security evaluations

Backup Reliability

Backups exist but recovery has never been tested

5. Risk Register Summary

High Risks: 4

Medium Risks: 4

Low Risks: 2

6. Recommendations & Roadmap
Phase 1 – 0–3 Months

Enforce MFA on internal apps

Fix offboarding process

Establish basic IR plan

Start vendor security reviews

Phase 2 – 3–6 Months

Implement log alerting / SIEM-lite

Improve patch compliance

Conduct phishing simulations

Phase 3 – 6–12 Months

Network segmentation redesign

Backup recovery testing

Annual tabletop exercises

7. Conclusion

These recommendations reduce operational, compliance, and reputational risk. Strengthening IAM, monitoring, vendor oversight, and incident response will improve resilience and support public trust in tolling operations.
