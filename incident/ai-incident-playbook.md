# AI incident playbook (template)

## 1. What counts
Any event where an AI system's behaviour causes, or could have caused, harm or a breach of duty, including near misses. See chapter 12 for examples.

## 2. First hour
| Step | Action | Who |
|---|---|---|
| 1 | Log the report, time of awareness, system, who is affected, is it ongoing | On-call / reporter |
| 2 | Contain: switch off feature, route to manual, block data flow, pin previous model | Technology owner |
| 3 | Preserve evidence: logs, inputs, outputs, versions, screenshots. Do not retrain or overwrite | Technology owner |
| 4 | Notify owner, accountable executive, privacy lead, security | On-call |

## 3. First day
- Assess severity, number affected, data involved.
- Decide on legal triggers with legal and the data protection officer.
- Agree customer and staff communication.
- Brief the board chair if Critical.

## 4. Severity
Critical: harm to many, sensitive data exposed, regulatory trigger, or systematically wrong automated decisions. High: harm to a group or possible breach of duty. Medium: contained error. Low: near miss.

## 5. Notification clock table (verify primary text and applicability)
| Source | Duty | Clock starts | Owner | Checked on |
|---|---|---|---|---|
| CERT-In AI Security Auditing Guidelines CISG-2026-04 | AI-related incident reporting, six hours per the guidelines as checked in Nov 2026 | Awareness | CISO | |
| DPDP Rules 2025 | Breach intimation; 72-hour detailed report; operative from 13 May 2027 unless brought forward | Awareness | DPO | |
| Sector regulator | [your regulator's rule] | | Compliance | |
| Customer and vendor contracts | [notice periods] | | Legal | |
| Insurance cover | [notice condition] | | Risk | |

## 6. After
Blameless review within [10] working days: what happened, why controls failed, actions with owners and dates. Update risk register, policy, training and tests. Report to committee and in the quarterly board report.

## 7. Contacts
Maintain a current list with a second contact for each vendor and out-of-hours numbers.
