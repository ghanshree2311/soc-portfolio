# SOC Analyst Portfolio — Ghanshree

> **B.Tech CSE** + **SC-300 (Microsoft Identity & Access Administrator)** → SOC Analyst track
> 6-week sprint: SIEM mastery, detection engineering, cloud identity security, hybrid investigations

---

## 🎯 Goal
Land a **SOC Analyst L1 / Security Operations Analyst** role at an MSSP or enterprise SOC within 6 weeks of starting this sprint.

## 🧩 Differentiator
Cloud identity security (Entra ID, Conditional Access, PIM, Identity Protection) + CS engineering foundation — most L1 analysts lack both.

---

## 📂 Repository Structure

```
soc-portfolio/
├── investigations/          # Full alert → verdict → containment writeups
│   ├── 01-bots-attacker.md
│   ├── 02-bots-malware.md
│   ├── 03-atomic-t1055.md
│   ├── 04-phishing-letsdefend.md
│   ├── 05-sentinel-hybrid.md
│   └── 06-c2-beaconing.md
├── sigma-rules/             # Detection rules (Sigma → SPL/KQL/Sentinel)
│   ├── impossible-travel.yml
│   ├── powershell-encoded.yml
│   └── lsass-comsvcs.yml
├── dashboards/              # SIEM dashboard JSON + screenshots
│   ├── splunk-process-tree.json
│   ├── splunk-network.json
│   └── splunk-file.json
├── runbooks/                # 1-page operational runbooks
│   └── phishing-triage.md
├── cheatsheets/             # Event IDs, SPL/KQL quick ref, ATT&CK
│   ├── event-ids.md
│   ├── spl-quickref.md
│   └── kql-quickref.md
├── notebooks/               # KQL/SPL practice notebooks
│   └── kql-practice.md
└── README.md
```

---

## 📊 Progress Tracker

Import `soc-sprint-tracker.csv` into Notion/Excel/Google Sheets.

- [ ] Week 1: SIEM Mastery
- [ ] Week 2: Windows Deep Dive
- [ ] Week 3: MITRE + Sigma
- [ ] Week 4: Simulated Investigations
- [ ] Week 5: Cloud + Hybrid SOC
- [ ] Week 6: Interview + Applications

---

## 🔧 Stack
| Layer | Tool |
|-------|------|
| SIEM | Splunk Free / Elastic Cloud / Microsoft Sentinel |
| EDR/Telemetry | Sysmon (SwiftOnSecurity config) + Atomic Red Team |
| Network | Zeek + Suricata |
| Forensics | Eric Zimmerman tools (EvtxECmd, PECmd, etc.) |
| Cloud Identity | Entra ID (SigninLogs, AuditLogs, Identity Protection) |
| Detection | Sigma → SPL / KQL / Sentinel KQL |

---

## 📝 Investigation Format (Standard)
Every writeup follows:

```
1. Alert Summary (source, severity, time)
2. Environment & Data Sources
3. Enrichment (IP reputation, hash, user context, geo)
4. Timeline (chronological events)
5. MITRE ATT&CK Mapping
6. Verdict (True/False Positive + confidence)
7. Containment Actions
8. Root Cause
9. Lessons Learned / Detection Gaps
10. IOCs (table)
```

---

## 📜 Certifications
- ✅ B.Tech CSE
- ✅ SC-300 (Microsoft Certified: Identity and Access Administrator)
- 🎯 Target: SC-200 (Security Operations Analyst) — after sprint

---

## 📬 Contact
- GitHub: [your-handle]
- LinkedIn: [your-handle]
- Email: [your-email]