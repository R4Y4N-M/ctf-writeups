# Racetrack Bank – TryHackMe

## Machine Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Racetrack Bank |
| Type | Web Application / Penetration Testing |
| Status | Completed |
| Completion Date | December 2026 |

---

## Objective

The objective of this room was to investigate the security of a simulated banking application, identify vulnerabilities within the target environment, assess application functionality, and investigate opportunities for unauthorized access and privilege escalation.

---

## Tools Used

Suggested assessment toolkit:

- Nmap — Network and service enumeration
- Gobuster — Web directory enumeration
- Burp Suite — Web application security testing
- Curl — HTTP request and response analysis
- Python — Scripting and automation
- CyberChef — Data encoding and decoding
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

Web enumeration focused on identifying accessible directories, application endpoints, and hidden resources.

```bash
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt
```

### HTTP Analysis

HTTP requests and responses were investigated to understand application behavior and identify potential security weaknesses.

```bash
curl -I http://TARGET_IP
```

### Application Analysis

The banking application's functionality was investigated with particular attention to authentication, authorization, session management, input validation, and business logic.

Burp Suite provides a useful environment for inspecting HTTP requests, application parameters, and server responses.

---

## Attack Path

The assessment followed a structured penetration testing methodology:

1. Network reconnaissance and service discovery.
2. Web application enumeration.
3. Investigation of application functionality.
4. Authentication and authorization assessment.
5. Identification of potential application security weaknesses.
6. System access and privilege assessment.
7. Completion of the challenge objectives.

---

## Post-Exploitation

The post-exploitation methodology focused on evaluating the impact of identified weaknesses and investigating system-level security controls.

Areas of investigation included:

- User accounts and permissions
- Application configuration files
- Sensitive information
- System security configurations
- Privileged processes
- File and directory permissions

Example local enumeration commands:

```bash
whoami
id
hostname
uname -a
```

---

## Lessons Learned

- Banking applications require strong server-side security controls.
- Business logic vulnerabilities may exist even when traditional security mechanisms are implemented.
- Authentication and authorization must be evaluated independently.
- Sensitive financial information requires appropriate access restrictions.
- Understanding application behavior is essential when investigating complex web applications.
- Automated tools should complement manual security testing.

---

## Skills Practiced

- Network reconnaissance
- Web application enumeration
- HTTP request analysis
- Business logic security assessment
- Authentication and authorization analysis
- Session management assessment
- Privilege escalation methodology
- Technical documentation

---

## Personal Reflection

Racetrack Bank provided an opportunity to approach penetration testing from the perspective of a financial web application.

The challenge encouraged me to pay closer attention to application functionality, user interactions, and the security controls responsible for protecting sensitive operations.

Completing this room strengthened my understanding of web application security and reinforced the importance of investigating business logic alongside traditional technical vulnerabilities. It also helped me develop a more analytical approach to assessing applications that handle sensitive information.
