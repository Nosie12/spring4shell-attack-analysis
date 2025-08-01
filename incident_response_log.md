# Incident Response Log – Spring4Shell Attack

## 🔎 Detection

**Date:** [Insert your timestamp]  
**Alert Type:** Firewall traffic anomaly  
**Initial Indicator:** High volume of POST requests to `/tomcatwar.jsp`

---

## 📊 Analysis

- Reviewed firewall logs and PoC exploit script
- Identified consistent patterns across all attack attempts
- Verified that all requests contained Spring4Shell payloads
- Originated primarily from Australia (suggests distributed botnet)

---

## 🛡️ Mitigation

- Drafted signature-based firewall rule recommendations:
  - Match on `.jsp` path + POST + content headers + body pattern
- Escalated findings to Network Security Team via formal email
- Logged and documented all payload behavior and source metadata

---

## 🧾 Artifacts Collected

- `firewall-logs.txt`
- Screenshot of dashboard and live log monitoring
- Exploit script (`spring4shell-exploit.py`)
