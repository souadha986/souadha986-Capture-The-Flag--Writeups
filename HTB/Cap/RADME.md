# Hack The Box — Cap

## 1. Overview
- **Platform:** Hack The Box
- **Operating System:** Linux
- **Difficulty:** Easy
- **Status:** In Progress

## 2. Reconnaissance

### Port Scanning

**Command:**
```bash
nmap -sC -sV -oN nmap.txt TARGET_IP
```

**Explanation:**  
This scan identifies open ports, runs default scripts, and attempts to identify service versions.

**Screenshot:**

![Nmap scan results](screenshots/nmap-scan.png)

## 3. Enumeration

Describe the services discovered, what you investigated, and the important findings.

**Screenshot:**

![Enumeration results](screenshots/enumeration.png)

## 4. Initial Access

Explain the vulnerability or weakness you discovered, the steps you performed in the authorized lab, and the evidence.

**Screenshot:**

![Initial access evidence](screenshots/initial-access.png)

## 5. Privilege Escalation

Document the permissions or misconfiguration you investigated, why it mattered, and how you validated the finding.

**Screenshot:**

![Privilege escalation evidence](screenshots/privilege-escalation.png)

## 6. Lessons Learned

- What I learned about reconnaissance.
- What I learned about Linux capabilities.
- How the weaknesses could be prevented.

## 7. Remediation

Explain how administrators could fix the vulnerabilities and reduce the risk.

