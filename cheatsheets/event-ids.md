# Critical Event IDs — SOC Quick Reference

## Windows Security Log
| ID | Name | SOC Use |
|----|------|---------|
| 4624 | Successful Logon | Lateral movement, logon types (3=Network, 10=RDP, 9=NewCredentials) |
| 4625 | Failed Logon | Brute force, password spray |
| 4634 | Logoff | Session analysis |
| 4648 | Explicit Credential Logon | Runas, Pass-the-Hash |
| 4672 | Special Privileges Assigned | Privilege escalation |
| 4688 | Process Creation | Command line anomalies (need audit policy) |
| 4698 | Scheduled Task Created | Persistence |
| 4703 | Token Right Adjusted | Privilege escalation |
| 4720 | User Account Created | Persistence |
| 4728/4732/4756 | Member Added to Security-Enabled Group | Privilege escalation |
| 4768 | Kerberos TGT Requested | Kerberoasting / AS-REP roasting |
| 4769 | Kerberos Service Ticket Requested | Kerberoasting |
| 4776 | NTLM Credential Validation | Pass-the-Hash |
| 5140 | Network Share Accessed | Lateral movement (SMB) |
| 5145 | Detailed File Share | SMB file access |
| 5156 | Windows Filtering Platform (allowed) | Network connections |

## Sysmon
| ID | Name | SOC Use |
|----|------|---------|
| 1 | Process Creation | Parent/child, command line |
| 2 | File Creation Time Changed | Timestomping |
| 3 | Network Connection | C2, lateral movement |
| 5 | Process Terminated | |
| 7 | Image Loaded | DLL injection, hijacking |
| 8 | CreateRemoteThread | Process injection |
| 10 | ProcessAccess | LSASS dump, credential theft |
| 11 | FileCreate | Malware drop, staging |
| 12/13/14 | Registry events | Persistence (Run keys, services) |
| 15 | FileCreateStreamHash | ADS (Alternate Data Streams) |
| 17/18 | Pipe Created/Connected | Named pipe C2 |
| 22 | DNS Query | C2, DGA, DNS tunneling |
| 23 | FileDelete | Anti-forensics |
| 255 | Error | Config issues |

## PowerShell
| ID | Name |
|----|------|
| 4103 | Module Logging |
| 4104 | Script Block Logging |
| 800 | Pipeline Execution |

## Entra ID / Azure AD (SigninLogs)
| Field | SOC Use |
|-------|---------|
| ResultType | 0 = success, 50126 = bad creds, 50053 = locked |
| Location / IPAddress | Impossible travel, anonymous IP, TOR |
| UserAgent | Token replay, unusual clients |
| AuthenticationRequirement | MFA bypass attempts |
| RiskLevelAggregated | Identity Protection signals |
| ConditionalAccessStatus | CA bypass attempts |
| AppDisplayName | Consent grants, OAuth abuse |