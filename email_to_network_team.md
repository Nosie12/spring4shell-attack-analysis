# 📧 Email to Network Security Team – Spring4Shell Mitigation Request

**From:** Nosipho – Cybersecurity Trainee (Telstra Forage Experience)  
**To:** Network Security Team (network.security@telstra.com)  
**Subject:** Urgent Firewall Rule Creation – Spring4Shell Attack Mitigation  
**Date:** August 2025

---


Dear Network Security Team,

Following an analysis of recent firewall logs, I’ve identified a coordinated exploitation attempt targeting the **Spring4Shell (CVE-2022-22965)** vulnerability.

Although the attacks originate from multiple IP addresses (distributed), they share identical payload structures and request patterns, making them suitable for signature-based blocking.

### 🔐 Recommended Blocking Criteria:

- **Request Path:** `/tomcatwar.jsp`
- **Header Keys to Block:**  
  - `suffix`  
  - `c1`  
  - `c2`
- **Request Body Signature (URL-encoded):**  
  - `class.module.classLoader.resources.context.parent.pipeline.first.pattern`  
  - Encoded strings like `%7Bc1%7D`, `%7Bc2%7D`, `%25%7Bc2%7Di`

These indicators are consistent across all malicious requests and align with the known Spring4Shell exploit proof-of-concept.

Implementing these signature-based rules at the firewall level should significantly mitigate further attack attempts.

Please let me know if you need additional log samples or decoded payload traces.

Kind regards,  
**Nosipho**  
Cybersecurity Analyst (Virtual Internship)  
Telstra Forage Program
