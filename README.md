# GRC & IT Risk Management Portfolio Project
## Maplewood Family Clinic – Risk Assessment & Compliance Demonstration

**Author:** Sayak Nath  
**Date:** June 2026  
**Role Targeted:** Junior GRC Analyst / Junior Security Analyst / IT Risk Analyst

---

## About This Project

This project simulates a full governance, risk, and compliance (GRC) engagement for
a fictional small medical practice, **Maplewood Family Clinic**. The clinic has
15 staff members, handles protected health information (PHI), and must comply with
HIPAA regulations.

The work follows a standard risk management lifecycle:
1. Identify critical assets
2. Identify threats and vulnerabilities
3. Perform a qualitative risk assessment
4. Map mitigating controls using NIST SP 800-53
5. Draft an enforceable security policy
6. Compile findings into an executive-friendly deliverable

This project demonstrates the core skills expected of a Junior GRC Analyst:
asset inventory, threat modeling, risk scoring, control selection, and policy writing.

---

## 1. Business Scenario

**Organization:** Maplewood Family Clinic  
**Sector:** Healthcare  
**Size:** 15 staff (doctors, nurses, receptionists, office manager, external IT contractor)  
**Key Tech:** On-premises EHR server, Windows workstations, cloud-hosted patient portal, Microsoft 365  
**Regulatory Pressure:** HIPAA (Health Insurance Portability and Accountability Act)

---

## 2. Asset Inventory

Assets were categorized into hardware, software, data, and people, focusing on
items critical to patient care and business operations.

| Category | Asset | Description |
|----------|-------|-------------|
| **Hardware** | On-premises server | Hosts EHR and billing database in locked server closet |
| | Front-desk workstations (x4) | Windows desktops for check-in, scheduling, EHR access |
| | Doctor/nurse workstations (x3) | Desktops/laptops in exam rooms for updating patient charts |
| | Network router/firewall appliance | Internet, Wi-Fi, network segmentation |
| | Multifunction printer/scanner (x2) | Print summaries, scan intake forms and insurance cards |
| **Software** | ClinicEHR | Core EHR application for patient medical records |
| | MedBill Pro | Billing software for invoices, claims, payments |
| | Microsoft 365 | Email, calendar, internal communication |
| | Patient Portal Web App | Cloud-hosted portal for appointments, lab results, messaging |
| | Windows 11 Pro | OS on all workstations, Active Directory-joined |
| **Data** | Electronic Health Records (PHI) | Diagnoses, prescriptions, lab results – HIPAA-protected |
| | Patient Demographics & Contacts | Names, addresses, insurance IDs – confidential |
| | Billing & Financial Data | Invoices, credit card logs, claim histories |
| | Employee HR Files | Payroll, background checks – internal use only |
| | Paper Intake Forms & Sign-in Sheets | Sensitive, stored at reception until scanned and shredded |
| **People** | Doctors & Nurses | Access full patient records, create clinical entries |
| | Front-desk Receptionists | Register patients, collect copays, scan insurance cards |
| | Practice Manager | Manages operations, user accounts, and security decisions |
| | IT Contractor (third-party) | Remote maintenance, administrative access to all systems |
| | Billing Specialist (external) | Processes insurance claims, accesses billing data |

---

## 3. Threat & Vulnerability Identification

Six realistic threats were identified, each mapped to affected assets and the
underlying vulnerability that makes the threat possible.

| # | Threat | Assets Affected | Vulnerability Exploited |
|---|--------|-----------------|-------------------------|
| 1 | Ransomware encrypts clinic files | Server, workstations, EHR, billing data | No offline backups; staff untrained on phishing; no advanced email filtering |
| 2 | Employee accidentally emails PHI to wrong recipient | Patient demographics, EHR | No DLP rules; staff not trained on verifying recipients for sensitive data |
| 3 | Disgruntled former IT contractor wipes billing database | Billing data, server | Remote access not revoked upon termination; no separation of duties for deletion |
| 4 | Patient data exposed via unpatched Patient Portal | Patient Portal, EHR | Web app not patched regularly; no web application firewall |
| 5 | Paper intake form left on front desk, read by another patient | Paper forms, patient demographics | No clean-desk policy; reception layout exposes documents to visitors |
| 6 | Doctor's laptop stolen from car, containing cached patient notes | Laptop, EHR (cached) | No full-disk encryption; no policy prohibiting leaving devices in vehicles |

---

## 4. Qualitative Risk Assessment (Inherent Risk)

Each threat was scored on Likelihood and Impact (1–5 scale) assuming no formal
security controls are in place. Risk Score = Likelihood × Impact.

| # | Threat | Likelihood | Impact | Score | Level |
|---|--------|------------|--------|-------|-------|
| 1 | Ransomware | 4 | 5 | 20 | Critical |
| 2 | Accidental PHI email | 3 | 4 | 12 | High |
| 3 | IT contractor wipes DB | 2 | 5 | 10 | High |
| 4 | Unpatched Patient Portal | 3 | 4 | 12 | High |
| 5 | Paper form privacy breach | 5 | 2 | 10 | High |
| 6 | Stolen doctor's laptop | 3 | 3 | 9 | Medium |

**Risk Level Key:**  
- Low (1–4): Accept, monitor  
- Medium (5–9): Manage with planned controls  
- High (10–14): Urgent controls needed  
- Critical (15–25): Immediate action required

---

## 5. Control Mapping (NIST SP 800-53)

For each threat, specific controls from NIST SP 800-53 were selected to reduce
likelihood, impact, or both. Controls are administrative, technical, or physical.

| Threat | Control(s) Applied | Type | Rationale |
|--------|-------------------|------|-----------|
| Ransomware | **CP-9** (Backups), **AT-2** (Training), **SI-3** (Anti-malware) | Technical, Administrative | Offline backups enable recovery; training reduces phishing success; AV blocks known malware |
| Accidental PHI email | **AT-2** (Training), **AC-4** (Information Flow Enforcement) | Administrative, Technical | DLP rules block unencrypted PHI from leaving email; training teaches recipient verification |
| Contractor wipes DB | **AC-2** (Account Mgmt), **AC-5** (Separation of Duties), **CP-9** (Backups) | Administrative, Technical | Immediate access revocation; dual authorization for deletions; backups for recovery |
| Unpatched Patient Portal | **SI-2** (Flaw Remediation), **RA-5** (Vulnerability Scanning) | Administrative/Technical, Detective | Monthly patching cycle; quarterly scans catch unpatched vulnerabilities early |
| Paper form privacy breach | **PE-2** (Physical Access), **MP-1** (Media Protection Policy) | Physical, Administrative | Clean-desk policy; reception redesign; forms secured immediately |
| Stolen doctor's laptop | **SC-28** (Protection at Rest), **AT-2** (Training) | Technical, Administrative | Full-disk encryption renders stolen data unreadable; training on mobile device safety |

---

## 6. Information Security Policy

A formal Access Control Policy was drafted to operationalize the selected controls,
enforce least privilege, and meet HIPAA requirements.

**Policy:** [Access Control Policy (MFC-POL-001)](#)  
*(Full text available in the appendix of the PDF export or in a separate policy file within this repository.)*

**Key rules established:**
- Unique user accounts, no sharing
- Immediate account disabling upon termination
- 12-character passwords with 90-day rotation
- MFA required for all remote access
- Encrypted email required for external PHI
- Clean-desk policy for physical PHI
- Separation of duties for critical database operations

---

## 7. Key Takeaways 

- **I can identify what matters:** I started with an asset inventory to focus on
  what's truly critical before listing threats.
- **I use frameworks, not opinions:** Threats were prioritized with a 5×5
  qualitative risk matrix, and controls came from NIST SP 800-53—the same
  framework federal agencies use.
- **I make controls real:** I translated NIST control IDs into a written policy
  that non-technical staff can follow.
- **I think in layers:** Every critical threat got preventive, detective, and
  corrective controls where possible.
- **I understand compliance drivers:** HIPAA wasn't just mentioned—it was baked
  into the risk assessment (breach notification, OCR fines) and the policy.



---

*This project was built as part of a self-directed GRC learning path.
Frameworks referenced: NIST SP 800-53 Rev. 5, HIPAA Security Rule.*
