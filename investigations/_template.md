# Investigation: [Title / Alert Name]

**Date**: YYYY-MM-DD
**Analyst**: Ghanshree
**Source Alert**: [SIEM name + rule name]
**Severity**: Low / Medium / High / Critical
**Status**: Open / Closed — True Positive / Closed — False Positive

---

## 1. Alert Summary
| Field | Value |
|-------|-------|
| Alert ID | |
| Triggered At (UTC) | |
| Source Host | |
| Source User | |
| Rule Logic | |

## 2. Environment & Data Sources
- SIEM: Splunk / Elastic / Sentinel
- Logs: Sysmon (1,3,7,8,10,11,12,13,22,23,255), PowerShell (4103,4104,800), Security (4624,4688,5156)
- Enrichment: VirusTotal, AbuseIPDB, OTX, ipinfo.io, WHOIS

## 3. Enrichment
| Indicator | Value | Reputation | Source |
|-----------|-------|------------|--------|
| IP | | | |
| Domain | | | |
| Hash (SHA256) | | | |
| User | | | |

## 4. Timeline (UTC)
| Time | Event | Log Source | Event ID | Notes |
|------|-------|------------|----------|-------|
| | | | | |

## 5. MITRE ATT&CK Mapping
| Tactic | Technique | ID | Evidence |
|--------|-----------|----|----------|
| | | | |

## 6. Verdict
**True Positive / False Positive** — Confidence: High / Medium / Low

Rationale:

## 7. Containment Actions
- [ ] Isolate host (EDR/Network)
- [ ] Disable account / reset creds
- [ ] Block IOCs (firewall/proxy)
- [ ] Quarantine files
- [ ] Notify stakeholders

## 8. Root Cause
## 9. Lessons Learned / Detection Gaps
## 10. IOCs
| Type | Value | Context |
|------|-------|---------|
| IP | | |
| Domain | | |
| Hash | | |
| File Path | | |
| Registry | | |
| Process | | |