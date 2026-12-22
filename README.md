# SOC Detection and Response Lab (Microsoft Sentinel)

**Status: in progress**

A home lab that collects Windows and Linux logs in Microsoft Sentinel, simulates attacks on isolated VMs, detects them with KQL and documents each investigation.

## Architecture

```
Windows Server VM (Security log, Sysmon) --+
                                           +--> Azure Arc + Azure Monitor Agent --> Log Analytics --> Microsoft Sentinel
Ubuntu VM (Syslog) ------------------------+
```

## Detections

| # | Detection | MITRE ATT&CK | Tested | False positives before / after tuning |
|---|---|---|---|---|
| 1 | [Brute force followed by a successful logon](detections/01_bruteforce_then_success.kql) | T1110 | No | - |
| 2 | [Encoded PowerShell command](detections/02_encoded_powershell.kql) | T1059.001, T1027 | No | - |
| 3 | [New account added to local Administrators](detections/03_new_local_admin.kql) | T1136.001, T1098 | No | - |

## Incident reports

None yet. Reports use [this template](incident-reports/TEMPLATE.md).

## Progress

- [ ] Azure subscription and budget alert
- [ ] Windows and Ubuntu VMs built and snapshotted
- [ ] Logs arriving in Sentinel
- [ ] Detections 1-3 tested
- [ ] First incident report published
- [ ] Detections 4-8 written and tested
- [ ] Alert enrichment script
- [ ] Two more incident reports

## Lessons learned

_To be filled in as the lab progresses._

## Safety

All attacks are simulated against VMs I own on an isolated lab network. This repo contains no real organisational data, credentials or subscription IDs.
