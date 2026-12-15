<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0F6E56,1D9E75,5DCAA5&height=190&section=header&text=Mahi%20Al%20Jaber&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Security%20Analyst%20%E2%80%94%20SOC%20%C2%B7%20Investigation%20%C2%B7%20Detection%20Engineering&descAlignY=56&descSize=17&animation=fadeIn" width="100%" alt="Mahi Al Jaber — Security Analyst (SOC &amp; Detection Engineering)"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&pause=1100&color=1D9E75&center=true&vCenter=true&width=760&lines=Alert+triage+%C2%B7+threat+investigation+%C2%B7+containment;Sysmon+%C2%B7+Active+Directory+%C2%B7+PCAP+%26+Phishing+DFIR;Sigma+detections+%C2%B7+Splunk+SPL+%C2%B7+Wazuh+SIEM;Endpoint,+identity,+network+%26+AWS+CloudTrail" alt="Alert triage, threat investigation, containment"/>

</div>

<p align="center">
  I work the alerts, and I write the detections that raise them.
</p>

<p align="center">
  <a href="mailto:mahialjaber.dev@gmail.com"><img height="28" src="https://img.shields.io/badge/mahialjaber.dev@gmail.com-C5221F?style=flat-square&logo=gmail&logoColor=white" alt="Email mahialjaber.dev@gmail.com"/></a>
  <a href="https://x.com/mahialjaver"><img height="28" src="https://img.shields.io/badge/%40mahialjaver-000000?style=flat-square&logo=x&logoColor=white" alt="X @mahialjaver"/></a>
  <img height="28" src="https://img.shields.io/badge/Chattogram,%20BD%20%C2%B7%20UTC%2B6-44506B?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNMTIgMS41YTcuNiA3LjYgMCAwIDAtNy42IDcuNmMwIDUuNiA3LjYgMTMuNCA3LjYgMTMuNHM3LjYtNy44IDcuNi0xMy40QTcuNiA3LjYgMCAwIDAgMTIgMS41em0wIDQuNGEzLjIgMy4yIDAgMSAxIDAgNi40IDMuMiAzLjIgMCAwIDEgMC02LjR6Ii8%2BPC9zdmc%2B&logoColor=white" alt="Chattogram, Bangladesh - UTC+6"/>
</p>

---

Blue team security analyst focused on alert triage, incident investigation, and detection engineering. I investigate across Windows/Sysmon event logs, Active Directory, network traffic, phishing artifacts, and AWS CloudTrail — treating on-prem and cloud as one timeline. In the lab, I run the attack, trace the telemetry, write the Sigma or SPL rule, and tune it until it survives normal traffic.

> **Verified Credential:** [TryHackMe SOC Level 1](https://tryhackme.com/certificate/THM-UV7LHQKCLC) (`THM-UV7LHQKCLC`) — 14 modules · 65 hands-on labs across cyber defense frameworks, phishing & PCAP forensics, endpoint DFIR, and SIEM threat detection.

---

## Things I've built

**[SOC-Log-Analysis-Datasets](https://github.com/mahialjaber/SOC-Log-Analysis-Datasets)** — Windows, web, firewall, and cloud logs with attack vectors embedded, MIT licensed. Curated synthetic dataset across 5 security domains with a hands-on hunting playbook. ![GitHub stars](https://img.shields.io/github/stars/mahialjaber/SOC-Log-Analysis-Datasets?style=flat-square)

**[investigation-casefiles](https://github.com/mahialjaber/investigation-casefiles)** — Structured alert triage and incident investigation case files: evidence timelines, disproving benign hypotheses, IOC extraction, and containment playbooks.

**[wazuh-setup-and-lab-tasks](https://github.com/mahialjaber/wazuh-setup-and-lab-tasks)** — 10 hands-on Wazuh detection engineering & threat hunting challenges: AWS CloudTrail, real-time FIM differential analysis, custom PCRE2 rules, VirusTotal CTI, active response containment, and OpenSearch Dev Tools REST querying.

**[Decodora](https://github.com/mahialjaber/Decodora)** — Zero-recipe, multi-layer payload unwrapper & IOC extractor for SOC triage, live on [GitHub Pages](https://mahialjaber.github.io/Decodora/): auto-peels up to 6 encoding layers (PowerShell `-enc`, Gzip/Deflate, Base85, Hex, Reversed scripts, SafeLinks/Proofpoint) and exports defanged IOCs 100% locally under strict `connect-src 'none'` CSP.

**[threat-detection-soc-lab](https://github.com/mahialjaber/threat-detection-soc-lab)** — End-to-end AWS & Windows detection lab: Splunk Universal Forwarder ingestion, custom SPL correlation searches, and Hydra / Atomic Red Team attack emulation mapped to MITRE ATT&CK. The whole pipeline, not a rule in isolation.

---

## In the lab

Techniques I've run end to end: executed the behaviour, pulled the telemetry, wrote the rule, tuned out the noise. Each row links to the write-up and evidence.

| Technique | ATT&CK | Telemetry | Detection logic |
|---|---|---|---|
| [RDP & SSH Brute Force](https://github.com/mahialjaber/wazuh-setup-and-lab-tasks/tree/main/tasks/task-05-active-defense-ip-blocking) | T1110.001 | Windows 4625/4624 & Linux `/var/log/secure` | Event correlation tracking failure surges followed by success + dynamic `firewall-drop` |
| [Encoded PowerShell Execution](https://github.com/mahialjaber/threat-detection-soc-lab) | T1059.001 | Windows 4688 (process creation) | Obfuscated Base64 CLI flags (`-e`, `-ec`, `-enc`, `pwsh.exe`) spawned by non-standard parents |
| [AWS IAM User Creation](https://github.com/mahialjaber/wazuh-setup-and-lab-tasks/tree/main/tasks/task-01-aws-cloudtrail-audit) | T1136.003 | CloudTrail (`aws-s3` wodle) | Root/privileged ARN invoking `CreateUser` via AWS Management Console or CLI |
| [System Binary Integrity Tampering](https://github.com/mahialjaber/wazuh-setup-and-lab-tasks/tree/main/tasks/task-02-realtime-fim-differential) | T1554 | Linux `syscheck` FIM (`inotify`) | Real-time differential diff alerts on unexpected file modifications in `/usr/bin/` |
| [Malicious Payload Drop + CTI Enrichment](https://github.com/mahialjaber/wazuh-setup-and-lab-tasks/tree/main/tasks/task-04-virustotal-threat-intel) | T1105 | FIM hash → `wazuh-integratord` | Automated VirusTotal API lookup matching known malicious hashes (e.g. EICAR 66/68 detection) |
| [Network Service Discovery](https://github.com/mahialjaber/wazuh-setup-and-lab-tasks/tree/main/tasks/task-08-suricata-nids-correlation) | T1046 | Suricata `eve.json` NIDS | Port scan signature (`Rule 86601`) paired with [scoped child suppression](https://github.com/mahialjaber/wazuh-setup-and-lab-tasks/tree/main/tasks/task-10-false-positive-tuning) (`Rule 100060`) |

Sample rules: [Wazuh custom rules tuned against live lab traffic →](https://github.com/mahialjaber/wazuh-setup-and-lab-tasks/blob/main/detections/local_rules.xml)

---

## Stack

<!--
  Stack badges. One fill colour per category, all >=4.5:1 with white text and
  visible against both GitHub themes (never use 0D1117 - it is the exact dark
  background colour, so the pill vanishes).

  Icons: `logo=<slug>` uses Simple Icons. Note that Microsoft, Amazon and
  Google icons were withdrawn from that set, so those slugs render nothing.
  Every other icon here is a hand-drawn SVG embedded as
  `logo=data:image/svg%2Bxml;base64,...` - self-contained, nothing to break.

  To add a badge, copy a neighbour and change the label; underscore = space,
  `--` = a literal hyphen, and %26 / %2F escape & and /.
-->

**SIEM &amp; Detection**

<p>
  <img height="34" src="https://img.shields.io/badge/Splunk_SPL-0F6E56?style=for-the-badge&logo=splunk&logoColor=white" alt="Splunk SPL"/>
  <img height="34" src="https://img.shields.io/badge/Wazuh_SIEM-0F6E56?style=for-the-badge&logo=wazuh&logoColor=white" alt="Wazuh SIEM"/>
  <img height="34" src="https://img.shields.io/badge/Sigma-0F6E56?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTE4LjYgMy40SDZsNyA4LjYtNyA4LjZoMTIuNiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuNiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B&logoColor=white" alt="Sigma"/>
</p>

**Endpoint &amp; Identity**

<p>
  <img height="34" src="https://img.shields.io/badge/Sysmon-1F5FA8?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNMS40IDMuMmgyMS4ydjEzLjRIMS40em0yLjMgMi4zdjguOGgxNi42VjUuNXoiLz48cGF0aCBkPSJNOC43IDE4LjFoNi42djIuNEg4Ljd6Ii8%2BPGNpcmNsZSBjeD0iMTIiIGN5PSI5LjkiIHI9IjIuNSIvPjwvc3ZnPg%3D%3D&logoColor=white" alt="Sysmon"/>
  <img height="34" src="https://img.shields.io/badge/Windows_Event_Logs-1F5FA8?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTIuNCAzLjJoOC4zdjguM0gyLjR6bTEwLjkgMGg4LjN2OC4zaC04LjN6TTIuNCAxMy40aDguM3Y4LjNIMi40em0xMC45IDBoOC4zdjguM2gtOC4zeiIvPjwvc3ZnPg%3D%3D&logoColor=white" alt="Windows Event Logs"/>
  <img height="34" src="https://img.shields.io/badge/Active_Directory-1F5FA8?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTkuMiAxLjhoNS42djQuOEg5LjJ6Ii8%2BPHBhdGggZD0iTTExLjMgNi42aDEuNHY0LjNoLTEuNHoiLz48cGF0aCBkPSJNNC4xIDEwLjloMTUuOHYxLjRINC4xeiIvPjxwYXRoIGQ9Ik00LjEgMTEuNmgxLjR2My40SDQuMXptNy4yIDBoMS40djMuNGgtMS40em03LjIgMGgxLjR2My40aC0xLjR6Ii8%2BPHBhdGggZD0iTTEuOCAxNWg1LjZ2NC44SDEuOHptNy40IDBoNS42djQuOEg5LjJ6bTcuNCAwaDUuNnY0LjhoLTUuNnoiLz48L3N2Zz4%3D&logoColor=white" alt="Active Directory"/>
</p>

**Network &amp; Cloud**

<p>
  <img height="34" src="https://img.shields.io/badge/Wireshark-116E7C?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark"/>
  <img height="34" src="https://img.shields.io/badge/Suricata_IDS-116E7C?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNMTIgMS40IDMuMiA0Ljh2Ni40YzAgNS4zIDMuNyAxMC4xIDguOCAxMS40IDUuMS0xLjMgOC44LTYuMSA4LjgtMTEuNFY0Ljh6bTAgMi41IDYuNCAyLjV2NC44YzAgNC0yLjYgNy42LTYuNCA4LjktMy44LTEuMy02LjQtNC45LTYuNC04LjlWNi40eiIvPjxwYXRoIGQ9Ik0xMiA3LjZhMy42IDMuNiAwIDEgMCAwIDcuMiAzLjYgMy42IDAgMCAwIDAtNy4yem0wIDJhMS42IDEuNiAwIDEgMSAwIDMuMiAxLjYgMS42IDAgMCAxIDAtMy4yeiIvPjwvc3ZnPg%3D%3D&logoColor=white" alt="Suricata IDS"/>
  <img height="34" src="https://img.shields.io/badge/AWS_CloudTrail-116E7C?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTE3LjQgMTIuOUg2LjZBNC43IDQuNyAwIDAgMSA2LjEgMy42YTYuMiA2LjIgMCAwIDEgMTEuNyAxLjUgNCA0IDAgMCAxLS40IDcuOHoiLz48Y2lyY2xlIGN4PSI1LjYiIGN5PSIxOC42IiByPSIyIi8%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxOC42IiByPSIyIi8%2BPGNpcmNsZSBjeD0iMTguNCIgY3k9IjE4LjYiIHI9IjIiLz48L3N2Zz4%3D&logoColor=white" alt="AWS CloudTrail"/>
</p>

**Triage &amp; Enrichment**

<p>
  <img height="34" src="https://img.shields.io/badge/VirusTotal-6D4AA6?style=for-the-badge&logo=virustotal&logoColor=white" alt="VirusTotal"/>
  <img height="34" src="https://img.shields.io/badge/CyberChef-6D4AA6?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTEyIDIuMmE0LjYgNC42IDAgMCAwLTQuMyAzQTQuNCA0LjQgMCAwIDAgMyA5LjZhNC40IDQuNCAwIDAgMCAzLjIgNC4ydjUuNGgxMS42di01LjRBNC40IDQuNCAwIDAgMCAyMSA5LjZhNC40IDQuNCAwIDAgMC00LjctNC40IDQuNiA0LjYgMCAwIDAtNC4zLTN6Ii8%2BPHBhdGggZD0iTTYuMiAyMC40aDExLjZ2MS44SDYuMnoiLz48L3N2Zz4%3D&logoColor=white" alt="CyberChef"/>
</p>

**Scripting &amp; OS**

<p>
  <img height="34" src="https://img.shields.io/badge/Python-44506B?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img height="34" src="https://img.shields.io/badge/PowerShell-44506B?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNMS40IDMuMmgyMS4ydjE3LjZIMS40em0yLjMgMi4zdjEzaDE2LjZ2LTEzeiIvPjxwYXRoIGQ9Ik01LjYgOC4xIDEwIDExLjhsLTQuNCAzLjd6Ii8%2BPHBhdGggZD0iTTExLjIgMTMuNmg2LjZ2MS45aC02LjZ6Ii8%2BPC9zdmc%2B&logoColor=white" alt="PowerShell"/>
  <img height="34" src="https://img.shields.io/badge/Linux-44506B?style=for-the-badge&logo=linux&logoColor=white" alt="Linux"/>
</p>

**Frameworks &amp; Emulation**

<p>
  <img height="34" src="https://img.shields.io/badge/MITRE_ATT%26CK-8C2F52?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTIuNiAyLjZoNS40VjhIMi42em02LjcgMGg1LjRWOEg5LjN6bTYuNyAwaDUuNFY4SDE2ek0yLjYgOS4zaDUuNHY1LjRIMi42em02LjcgMGg1LjR2NS40SDkuM3ptNi43IDBoNS40djUuNEgxNnpNMi42IDE2aDUuNHY1LjRIMi42em02LjcgMGg1LjR2NS40SDkuM3ptNi43IDBoNS40djUuNEgxNnoiLz48L3N2Zz4%3D&logoColor=white" alt="MITRE ATT&amp;CK"/>
  <img height="34" src="https://img.shields.io/badge/NIST_SP_800--61-8C2F52?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNOC42IDEuNGg2Ljh2Mi4yaDQuMnYxOUg0LjR2LTE5aDQuMnpNNi43IDUuOXYxNC40aDEwLjZWNS45aC0xLjl2MS45SDguNlY1Ljl6bTIuMiA1LjJoNi4yVjEzSDguOXptLTEuNiA0LjRoNy44djEuOUg3LjN6Ii8%2BPC9zdmc%2B&logoColor=white" alt="NIST SP 800-61"/>
  <img height="34" src="https://img.shields.io/badge/Atomic_Red_Team-8C2F52?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPGcgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuNCI%2BPGVsbGlwc2UgY3g9IjEyIiBjeT0iMTIiIHJ4PSIxMC40IiByeT0iNC4zIiB0cmFuc2Zvcm09InJvdGF0ZSgzNSAxMiAxMikiLz48ZWxsaXBzZSBjeD0iMTIiIGN5PSIxMiIgcng9IjEwLjQiIHJ5PSI0LjMiIHRyYW5zZm9ybT0icm90YXRlKC0zNSAxMiAxMikiLz48L2c%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMy4zIi8%2BPC9zdmc%2B&logoColor=white" alt="Atomic Red Team"/>
</p>

---

## How I work an alert

**Scope before anything else.** One host or many, one identity or many. That answers whether this is a ticket or an incident.

**Look for what disproves me.** Writing down the benign explanation first stops me from building a story around the first suspicious field I see.

**Enrich, then escalate.** Identity, owner, change history, reputation. An escalation with no context is a forwarded email.

**Verdict with a confidence level.** "Likely benign, medium confidence, here's what would change my mind" hands off cleanly. "Suspicious" doesn't.

**Every false positive is a tuning ticket.** A rule nobody trusts is worse than no rule.

---

<p align="center">
  <sub>Open to Security Analyst, SOC, and Detection Engineering roles — remote or relocating. Happy to walk through any investigation or detection in <a href="https://github.com/mahialjaber/investigation-casefiles">investigation-casefiles</a> or <a href="https://github.com/mahialjaber/threat-detection-soc-lab">threat-detection-soc-lab</a>.</sub>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0F6E56,1D9E75,5DCAA5&height=90&section=footer" width="100%" alt=""/>
