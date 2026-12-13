# CIS Controls v8 Implementation Assessment — Brightloop (Fictional SaaS Company)

**Company:** Brightloop — 50-person B2B SaaS startup. Assets: customer database (business contact info + usage data only), AWS infrastructure, employee laptops (mixed company-issued/BYOD), GitHub repositories, Google Workspace, Slack.
**Date:** 2026-12-13
**Standard referenced:** CIS Critical Security Controls v8, Implementation Group 1 (IG1) safeguards

## 1. Purpose

The CIS Controls are a prioritized, practitioner-written set of 18 defensive actions, ordered roughly by impact — not an abstract management-system standard like ISO 27001, but a concrete "do these things" list. CIS groups the underlying 153 safeguards into three **Implementation Groups (IGs)**: IG1 is basic cyber hygiene every organization should have regardless of size or risk profile; IG2 and IG3 add progressively more sophisticated controls for organizations with more resources or higher-risk data. For a 50-person startup, **IG1 is the realistic and appropriate target** — pursuing IG2/IG3 safeguards before IG1 is fully in place is a common and avoidable mistake.

## 2. Key concepts used throughout

- **CIS Control** — one of 18 top-level categories of defensive action (e.g. "Account Management," "Data Recovery")
- **Safeguard** — a specific, actionable practice within a control (CIS Controls v8 has 153 total, 56 of which are IG1)
- **Implementation Group (IG1/IG2/IG3)** — a tiered prioritization: IG1 = essential cyber hygiene for every organization; IG2/IG3 = additional controls for organizations with more mature security programs or higher-risk data
- **Implementation status** — rated per control, scoped to IG1 safeguards only, as:
  - **Implemented** — IG1 safeguards for this control are in place and operating
  - **Partially Implemented** — some IG1 safeguards exist, but coverage is incomplete or unenforced
  - **Not Implemented** — IG1 safeguards for this control do not exist yet

## 3. Scope note

Controls **16 (Application Software Security)** and **18 (Penetration Testing)** are excluded from this assessment's IG1 scope — both are IG2/IG3-weighted in CIS's own framework, and neither is a realistic near-term priority for a 50-person company that isn't shipping security-critical software to external customers. Pursuing them before the 16 controls below are solid would be scope creep, not good prioritization — the same reasoning used to scope the SOC 2 Readiness Assessment to 3 of 5 Trust Services Criteria.

## 4. Implementation assessment (16 controls, IG1 scope)

| # | CIS Control | Current State | Status | Remediation Action |
|---|---|---|---|---|
| 1 | Inventory and Control of Enterprise Assets | No formal, maintained inventory of laptops, servers, or cloud assets exists (same gap identified in the ISO 27001 assessment) | **Not Implemented** | Build and maintain an asset register covering company-issued and BYOD devices, with an owner assigned to each |
| 2 | Inventory and Control of Software Assets | No inventory of approved SaaS tools or installed software exists; tools like Slack, Notion, Dropbox were adopted ad hoc | **Not Implemented** | Build a software/SaaS asset register; require new tool adoption to go through the vendor risk review process |
| 3 | Data Protection | 4-tier Data Classification Policy exists; no technical enforcement (DLP) verifying data isn't moved outside approved channels | **Partially Implemented** | Maintain classification policy; evaluate lightweight DLP or access logging to verify policy is followed, not just written |
| 4 | Secure Configuration of Enterprise Assets and Software | No documented secure-configuration baseline for laptops or cloud services; defaults are generally used as-is | **Not Implemented** | Define a minimum secure-configuration baseline (disk encryption, screen lock, disabled unnecessary services) and apply it to all company-issued devices |
| 5 | Account Management | Access Control Policy defines least-privilege RBAC; quarterly access reviews are policy but not consistently evidenced as performed | **Partially Implemented** | Run and document quarterly access reviews with sign-off (same gap flagged in the SOC 2 assessment, CC6) |
| 6 | Access Control Management | MFA mandated for all accounts per Password Policy | **Implemented** | Maintain; periodically confirm MFA is technically enforced, not just written policy |
| 7 | Continuous Vulnerability Management | A one-time Nmap vulnerability scan was performed against a lab environment (see Vulnerability Management Report project) — this is a point-in-time exercise, not a continuous program at the company level | **Partially Implemented** | Stand up a recurring vulnerability scanning cadence (e.g. monthly) against actual Brightloop infrastructure, not a one-time assessment |
| 8 | Audit Log Management | AWS CloudTrail logging is enabled but not actively reviewed or alerted on (same gap identified in the ISO 27001 and SOC 2 assessments) | **Not Implemented** | Implement automated alerting and assign a defined log review cadence — this gap shows up consistently across all three framework assessments in this portfolio, which is itself a signal of how foundational it is |
| 9 | Email and Web Browser Protections | No email security gateway or browser hardening policy exists; the Phishing Investigation project demonstrates *response* capability, not *prevention* controls | **Not Implemented** | Deploy basic email filtering (e.g. built-in Google Workspace phishing/malware protection, properly configured) and a browser security baseline |
| 10 | Malware Defenses | No endpoint antivirus/EDR solution is deployed on company laptops | **Not Implemented** | Deploy endpoint protection on all company-issued devices as a baseline control |
| 11 | Data Recovery | AWS database backups run automatically; laptops are not backed up; no restoration has ever been tested (same gap identified in the ISO 27001 assessment) | **Partially Implemented** | Extend backup coverage to laptops or mandate cloud-only storage; test a full restoration at least annually |
| 12 | Network Infrastructure Management | AWS security groups exist but are not formally reviewed on a schedule; no network diagram or documented architecture | **Partially Implemented** | Document network architecture; review security group rules on a defined cadence, not only when something breaks |
| 13 | Network Monitoring and Defense | No network-level monitoring or alerting is deployed for Brightloop's actual production environment (the SOC Detection Lab project demonstrates this skill in a personal lab, not deployed here) | **Not Implemented** | Extend logging/alerting coverage (Control #8) to include network-level anomaly detection, not just account activity |
| 14 | Security Awareness and Skills Training | Ad hoc; new hires get a brief verbal mention, no recurring program (same gap identified in the ISO 27001 assessment) | **Not Implemented** | Stand up a recurring, at least annual, security awareness training program with phishing-simulation testing |
| 15 | Service Provider Management | Vendor Risk Assessment project scored 6 SaaS vendors, but this isn't yet a recurring, documented process applied to every vendor before onboarding | **Partially Implemented** | Formalize vendor risk review as a mandatory gate before adopting any new SaaS tool (same recommendation as SOC 2 CC9) |
| 17 | Incident Response Management | A NIST SP 800-61–based IR playbook exists and was stress-tested through a live tabletop exercise, with 4 real gaps found and fixed | **Implemented** | Maintain; re-run the tabletop exercise periodically (e.g. annually) to keep the playbook current as the company changes |

## 5. Implementation summary (16 controls assessed)

- **Implemented:** 2 of 16 (13%)
- **Partially Implemented:** 6 of 16 (37%)
- **Not Implemented:** 8 of 16 (50%)

**Why this looks worse than the ISO 27001 and SOC 2 results, and why that's honest, not inconsistent:** CIS Controls are more concrete and operational than ISO 27001 or SOC 2's Common Criteria — they ask "is antivirus actually deployed?" rather than "is there a policy about malware?" A company can look reasonably mature against a management-system standard while still failing basic technical hygiene checks like endpoint protection or email filtering. That gap is realistic and common at early-stage companies that wrote good policies before deploying the technical controls to back them.

**The one genuinely strong result — Incident Response Management (#17) — is strong for a specific reason:** it's the one control in this entire portfolio that was *tested*, not just documented. The IR Playbook project ran a live tabletop exercise and found real gaps before calling it done. That's the difference a readiness assessment is supposed to catch, and it shows up clearly here.

## 6. Prioritized remediation roadmap

**Immediate — foundational, blocks everything else:**
1. Asset inventory, hardware and software (#1, #2)
2. Turn on log alerting, not just passive collection (#8)
3. Deploy endpoint protection (malware defenses) (#10)

**Near-term:**
4. Secure configuration baseline for devices (#4)
5. Email/browser protection configuration (#9)
6. Recurring vulnerability scanning cadence (#7)
7. Security awareness training program (#14)
8. Document access reviews with evidence (#5)
9. Network architecture documentation and scheduled rule review (#12)

**Medium-term:**
10. Network-level monitoring and defense (#13)
11. Formalize vendor risk review as a mandatory gate (#15)
12. Extend and test backups fully (#11)
13. Technical DLP evaluation (#3)

**Already solid — maintain:**
- Access Control Management / MFA (#6)
- Incident Response Management (#17)

## 7. What this demonstrates

- Correctly scoping an assessment to the right Implementation Group (IG1) instead of chasing every control equally
- Distinguishing a **policy-level** control from a **technically enforced, operational** one — the core difference this assessment surfaces compared to the ISO 27001 and SOC 2 assessments
- Recognizing when the *same underlying gap* (logging/alerting, asset inventory, vendor review) shows up across multiple frameworks, and treating that as a signal of priority rather than re-explaining it three separate times
- Honest reporting of a weaker overall result than the other two framework assessments, with a clear explanation of why that's a realistic artifact of CIS's more concrete, technical framing — not a contradiction in the underlying company's posture
