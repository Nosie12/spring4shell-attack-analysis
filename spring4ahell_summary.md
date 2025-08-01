# Spring4Shell Vulnerability Summary

## CVE-2022-22965 – Spring4Shell

Spring4Shell is a critical remote code execution (RCE) vulnerability in the Spring Framework. It impacts Java applications that run on Apache Tomcat with Spring dependency injection enabled.

### 🧠 How It Works

The vulnerability allows attackers to:

- Abuse the `classLoader` in Spring’s data-binding functionality
- Modify internal server configurations (e.g., logging pipelines)
- Deploy a **webshell** like `/tomcatwar.jsp` to gain persistent access

### 🔥 Proof of Concept Key Elements

- POST request with custom headers:
  - `suffix`, `c1`, `c2`
- Body manipulates:
  - `class.module.classLoader.resources.context.parent.pipeline.first.pattern`
- Payload drops a `.jsp` file to `/webapps/ROOT/`

### 💥 Real-World Impact

- Full server compromise
- Remote command execution via browser (e.g., `tomcatwar.jsp?pwd=j&cmd=whoami`)
