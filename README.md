# 🏥 Comprehensive Cybersecurity Program Design — Military Hospital

> A full-lifecycle GRC project designing, documenting, and evaluating an enterprise cybersecurity program for a medium-to-large Military Hospital, aligned with **NIST CSF 2.0** and dual compliance requirements (PHI + Military Classified Data).

---

## 📌 Project Overview

This project demonstrates end-to-end **Governance, Risk, and Compliance (GRC)** capabilities through the design of a complete cybersecurity program for a military healthcare environment. The program addresses the unique dual-threat landscape of protecting **Protected Health Information (PHI)** alongside **classified military data**, while ensuring 24/7 operational continuity for critical patient care systems.

---

## 🎯 Key GRC Skills Demonstrated

| Skill Area | What Was Applied |
|---|---|
| **Framework Alignment** | Full mapping to NIST CSF 2.0 (Govern, Identify, Protect, Detect, Respond, Recover) |
| **Risk Assessment** | Qualitative risk matrix with 9 identified risks, likelihood/impact scoring, and mitigation strategies |
| **Policy Development** | 5 enterprise security policies authored from scratch |
| **Asset Classification** | 8-category asset inventory mapped to a 4-tier data classification model |
| **Business Impact Analysis** | RTO/RPO defined for Tier 1 & Tier 2 critical assets |
| **KPI Design** | 5 measurable KPIs tied to NIST CSF functions and CIA goals |
| **Governance Design** | RACI-style governance structure (CISO, CSCC, SOC, CAB, HR) |
| **Budget Justification** | $2.97M Year-1 budget breakdown for ZTA and IoMT programs |
| **Compliance Awareness** | HIPAA breach notification, PHI handling, classified data requirements |

---

## 🗂️ Project Scope

### Organization Profile
- **Type:** Medium-to-Large Military Hospital
- **Operation:** 24/7 critical healthcare services
- **Users:** ~5,000 staff/personnel
- **IoMT Devices:** ~3,000 networked medical devices
- **Threat Profile:** APTs targeting both PHI and classified military intelligence

### Critical Assets Identified
1. **Electronic Health Record (EHR/HIS)** — Top Secret / Confidential PHI
2. **Internet of Medical Things (IoMT)** — Smart infusion pumps, patient monitors
3. **Core Database Servers** — EHR, PACS, hospital management systems
4. **Identity and Access Management (IAM) System** — Active Directory, privileged credentials
5. **Pharmacy & Lab Information Systems (PIS/LIS)** — Life-critical dispensing and diagnostics

---

## 📋 Security Policies Developed

| Policy | Purpose |
|---|---|
| **Application Security Policy** | SSDLC, threat modeling, mandatory pen testing for critical apps |
| **Security Change Management Policy** | Risk-assessed change classification (Standard / Normal / Emergency) |
| **Logs & Monitoring Policy** | SIEM integration, 12-month immutable log retention, SOC monitoring |
| **HR Cybersecurity Policy** | Background checks, annual training, Joiners-Movers-Leavers process |
| **Acceptable Use Policy (AUP)** | PHI access controls, IoMT usage rules, need-to-know enforcement |

---

## ⚠️ Risk Assessment

Top risks identified and mapped to mitigations:

| Risk ID | Asset | Threat | Risk Level | Primary Control |
|---|---|---|---|---|
| R-01 | EHR System | Ransomware via phishing | **Critical** | EDR + Security Awareness Training |
| R-02 | IoMT Devices | Unauthorized tampering | **High** | Network Segmentation + Physical Controls |
| R-03 | Core Database | Insider threat / data exfiltration | **High** | PAM + SIEM |
| R-04 | PIS/LIS | Unpatched vulnerability | **Medium** | Patch Management + BC/DR |
| R-05 | Network | DoS on external perimeter | **Medium** | DDoS Protection + WAF |

---

## 🔄 NIST CSF 2.0 Alignment

```
GOVERN  →  CISO oversight, CSCC approval, policy ownership
IDENTIFY →  Asset inventory, data classification, risk assessments
PROTECT  →  MFA, encryption, SSDLC, access controls, 5 security policies
DETECT   →  SIEM continuous monitoring, SOC operations, Logs & Monitoring Policy
RESPOND  →  Incident Response Plan (IRP), CSIRT, containment procedures
RECOVER  →  BC/DR plan, 3-2-1 backup rule, warm site failover
```

---

## 📊 KPIs & Evaluation Framework

| KPI | Formula | CSF Function |
|---|---|---|
| SSDLC Compliance Rate | Projects with Threat Modeling / Total New Projects × 100 | Govern / Protect |
| MTTR Critical Vulnerabilities | Avg. time from discovery to remediation | Respond |
| Security Vulnerability Density | (Critical + High Vulnerabilities / Lines of Code) × 1000 | Protect |
| Pen Test Coverage | Critical Apps Tested Annually / Total Critical Apps × 100 | Identify |
| MFA Usage Rate | Privileged Users with MFA / Total Privileged Users × 100 | Protect |

---

## 🏗️ BC/DR Plan Summary

| Tier | Asset | RTO | RPO |
|---|---|---|---|
| **Tier 1 (Critical)** | EHR System, IoMT Infrastructure | < 4 Hours | < 15 Minutes |
| **Tier 2 (High)** | PIS/LIS, PACS Systems | < 24 Hours | < 4 Hours |

**Strategy:** 3-2-1 Backup Rule · Warm Site for EHR · Manual downtime procedures for clinical staff

---

## 🚀 Strategic Recommendations

1. **Zero Trust Architecture (ZTA)** — Continuous verification for every user and device
2. **Advanced IoMT Security Program** — Dedicated segmentation and anomaly detection (e.g., Med-DR)
3. **Cyber Threat Intelligence (CTI) Integration** — APT feeds into SOC/SIEM
4. **SOAR Implementation** — Automate incident containment to reduce MTTR
5. **Secure Software Supply Chain** — Third-party vendor risk management for clinical systems

### Implementation Roadmap

| Phase | Duration | Key Objectives | Budget (Year 1) |
|---|---|---|---|
| Phase 1: Foundation | 6 Months | ZTA Identity (MFA), IoMT Asset Inventory | $1,200,000 |
| Phase 2: Deployment | 12 Months | ZTA Microsegmentation, IoMT Platform, CTI Feeds | $1,770,000 |
| Phase 3: Optimization | 18 Months | SOAR, Full IoMT Enforcement, Supply Chain Controls | Year 2/3 Budget |

**Total Year 1 Budget: $2,970,000 USD**

---

## 🏛️ Governance Structure

| Role | Responsibility |
|---|---|
| **CSCC** | Strategic oversight, budget approval, policy sign-off |
| **CISO** | Program ownership, day-to-day security leadership |
| **SOC** | Continuous monitoring, incident detection and response |
| **CAB** | Change review and security risk assessment |
| **HR** | Training execution, Joiners-Movers-Leavers enforcement |
| **Biomedical IT** | IoMT device lifecycle and change management |

---

## 🛠️ Tools & Frameworks Referenced

`NIST CSF 2.0` · `HIPAA` · `SIEM` · `EDR` · `PAM` · `Zero Trust Architecture` · `SOAR` · `IoMT Security` · `MFA` · `WAF` · `IPS/IDS` · `NAC` · `AES-256 Encryption`

---

## 👤 Author

[sabahcycommand]
Cybersecurity Operations — GRC Track  
Submitted: November 2024

---

> *This project was developed as part of a Cybersecurity Operations course. All data, budgets, and scenarios are hypothetical and intended for academic demonstration purposes.*
