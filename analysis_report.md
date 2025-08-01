# 🛡️ Spring4Shell Attack – Firewall Log Analysis Report

## 🔍 Objective

This report documents the analysis of suspicious firewall logs linked to an active exploit targeting the **Spring4Shell (CVE-2022-22965)** vulnerability. The goal is to identify consistent attack patterns that can be used to define a firewall rule for mitigation.

---

## 📁 Data Sources

- **Firewall Logs**: Screenshots and log exports from Telstra infrastructure
- **Exploit Payload**: Python-based PoC exploit script simulating the Spring4Shell attack

---

## 📊 Observations

### ✅ Consistent Attack Signatures

| Pattern Type     | Value / Description |
|------------------|---------------------|
| **HTTP Method**  | POST                |
| **Target Path**  | `/tomcatwar.jsp`    |
| **Payload Type** | URL-encoded body    |
| **Header Fields**| `suffix`, `c1`, `c2` |
| **Body Parameters** | `class.module.classLoader.resources.context.parent.pipeline.first.*` |
| **Source IP**    | Varied (Distributed), mostly from AU |
| **Protocol**     | HTTP/1.1            |

---

## 💣 Key Payload Characteristics

The payload attempts to exploit Spring's class loader to upload a malicious `.jsp` webshell.

**Example of decoded payload snippet:**

```java
<% if("j".equals(request.getParameter("pwd"))) {
    java.io.InputStream in = Runtime.getRuntime().exec(request.getParameter("cmd")).getInputStream();
    ...
} %>
