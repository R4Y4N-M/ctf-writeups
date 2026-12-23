# Harder – TryHackMe

## Machine Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Harder |
| Operating System | Linux |
| Type | Boot2Root |
| Status | Completed |
| Completion Date | December 2026 |

---

## Objective

The objective of this room was to identify vulnerabilities within the target environment, investigate web application security weaknesses, obtain initial access, and escalate privileges within the authorized laboratory environment.

---

## Tools Used

- Nmap — Network and service enumeration
- Gobuster — Web directory enumeration
- Burp Suite — Web application security testing
- Curl — HTTP request and response analysis
- Git — Source code and repository analysis
- Python — Scripting and automation
- Netcat — Network communication
- SSH — Remote system access
- LinPEAS — Linux privilege escalation enumeration
- Linux Terminal — Manual system enumeration

---

## Enumeration

### Nmap

Initial network enumeration focused on identifying open ports, running services, and potential entry points.

```bash
nmap -sC -sV TARGET_IP
```

### Web Enumeration

Web application enumeration focused on discovering hidden resources, application functionality, and potential security misconfigurations.

```bash
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt
```

### HTTP Analysis

HTTP requests and responses were investigated to understand application behavior and identify potential security weaknesses.

```bash
curl -I http://TARGET_IP
```

Burp Suite can also be used to inspect application requests, parameters, and authentication mechanisms.

### Source Code Analysis

Source code analysis focuses on identifying insecure application logic, sensitive information exposure, and weaknesses in authentication or authorization mechanisms.

---

## Attack Path

The assessment followed a structured penetration testing methodology:

1. Network reconnaissance and service discovery.
2. Web application enumeration.
3. Investigation of application logic and accessible resources.
4. Identification of potential security weaknesses.
5. Initial access assessment.
6. Local system enumeration.
7. Privilege escalation assessment.
8. Completion of the challenge objectives.

---

## Post-Exploitation

Local enumeration focused on understanding the target environment, identifying insecure configurations, and investigating privilege escalation opportunities.

Example enumeration commands:

```bash
whoami
id
hostname
uname -a
```

Areas of investigation included:

- User accounts and group memberships
- File and directory permissions
- Application configuration files
- Privileged processes
- System binaries
- Access control mechanisms

---

## Lessons Learned

- Web application enumeration requires attention to application logic as well as hidden resources.
- Source code analysis can reveal weaknesses that automated scanners may overlook.
- Authentication and authorization mechanisms require separate evaluation.
- Insecure configurations can contribute to larger security compromises.
- Manual enumeration remains essential when investigating complex environments.

---

## Skills Practiced

- Network reconnaissance
- Web application enumeration
- HTTP request analysis
- Source code analysis
- Authentication security assessment
- Linux system enumeration
- Privilege escalation methodology
- Technical documentation

---

## Personal Reflection

Harder challenged me to move beyond basic enumeration techniques and adopt a more analytical approach to penetration testing.

The room reinforced the importance of understanding application behavior rather than relying exclusively on automated tools. It also encouraged me to investigate how different components of a target environment interact and how individual security weaknesses can contribute to a broader compromise.

Completing this challenge strengthened my problem-solving abilities, technical patience, and confidence when approaching more complex penetration testing scenarios.
