# CIS Controls v8 Implementation Assessment

A CIS Critical Security Controls v8 implementation assessment of a fictional 50-person B2B SaaS company ("Brightloop" — same company as the rest of this GRC series), scoped to Implementation Group 1 (IG1 — basic cyber hygiene), rated Implemented / Partially Implemented / Not Implemented across 16 controls, with a prioritized remediation roadmap.

This is the 15th project in my security portfolio, extending the GRC series to cover CIS Controls — a concrete, practitioner-focused framework that many job postings list alongside SOC 2 and ISO 27001.

## Why this project matters

CIS Controls are more operational than ISO 27001 or SOC 2: instead of asking "is there a policy," they ask "is the control technically in place." Running this assessment on the same company already covered by the ISO 27001 Gap Assessment and SOC 2 Readiness Assessment exposes a realistic pattern — a company can look reasonably mature against management-system standards while still missing basic technical hygiene like endpoint protection or email filtering.

## Scope decision

Scoped to **Implementation Group 1 (IG1)** — basic cyber hygiene appropriate for every organization, not IG2/IG3, which assume more mature security programs or higher-risk data. Controls 16 (Application Software Security) and 18 (Penetration Testing) are explicitly excluded as out of realistic scope for an early-stage company, the same deliberate-scoping approach used in the SOC 2 Readiness Assessment.

## Implementation summary (full detail and reasoning in [`REPORT.md`](REPORT.md))

| Status | Count |
|---|---|
| ✅ Implemented | 2 of 16 |
| ⚠️ Partially Implemented | 6 of 16 |
| ❌ Not Implemented | 8 of 16 |

**This looks weaker than the ISO 27001 and SOC 2 results on purpose, not by accident:** CIS Controls ask concrete technical questions ("is antivirus deployed?") rather than policy-level ones ("is there a malware policy?"). The one standout result — **Incident Response Management**, rated Implemented — is strong for a specific, honest reason: it's the one control in this portfolio that was actually *tested* via a live tabletop exercise, not just documented.

## Skills demonstrated

- Correctly scoping to the right Implementation Group instead of treating every CIS safeguard as equally urgent
- Distinguishing a policy-level control from a technically enforced one — the core lens this assessment adds on top of the ISO 27001 and SOC 2 work
- Recognizing when the same underlying gap (logging/alerting, asset inventory, vendor review) recurs across multiple frameworks, rather than treating each assessment as unrelated
- Reporting an honestly weaker result without softening it, and explaining precisely why that's realistic rather than contradictory

## Running it yourself

Pick the 16 CIS Controls realistic for an organization your size (skip Application Software Security and Penetration Testing unless genuinely in scope), and for each, assess only the IG1 safeguards: is the control technically enforced, not just written as policy? Rate honestly, and don't be surprised if the result looks worse than a policy-focused framework assessment of the same company — that's the point of using a more concrete framework.
