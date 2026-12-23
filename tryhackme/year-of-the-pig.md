# Year of the Pig – TryHackMe

## Machine Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Year of the Pig |
| Type | Boot2Root |
| Status | Completed |
| Completion Date | December 2026 |

---

## Objective

The objective of this room was to identify security weaknesses, investigate exposed services, obtain initial access, and escalate privileges within the authorized target environment.

---

## Tools Used

Common assessment tools to retain where used:

- Nmap — Network and service enumeration
- Gobuster — Web directory enumeration
- Burp Suite — Web application testing
- Hydra — Authentication security testing
- John the Ripper — Password hash analysis
- Curl — HTTP request analysis
- Netcat — Network communication
- SSH — Remote system access
- LinPEAS — Linux privilege escalation enumeration
- Linux Terminal — Manual system enumeration

---

## Enumeration

### Nmap

Network enumeration was performed to identify open ports, running services, and potential entry points.

```bash
nmap -sC -sV TARGET_IP
```

### Web Enumeration

Web enumeration focuses on discovering accessible directories, hidden resources, and potential application security weaknesses.

Example command:

```bash
gobuster dir -u http://TARGET_IP -w /usr/share/wordlists/dirb/common.txt
```

### Service Enumeration

Identified services were investigated to determine potential security weaknesses, authentication mechanisms, and accessible resources.

---

## Attack Path

The assessment followed a structured penetration testing methodology:

1. Network reconnaissance and service discovery.
2. Investigation of exposed services.
3. Identification of potential authentication and configuration weaknesses.
4. Establishment of initial access.
5. Local system enumeration.
6. Privilege escalation assessment.
7. Completion of the challenge objectives.

---

## Post-Exploitation

Following initial access, local enumeration focused on understanding system configurations and identifying potential privilege escalation opportunities.

Areas of investigation included:

- User accounts and group memberships
- File and directory permissions
- System configuration files
- Running services
- Privileged processes
- Accessible sensitive information

---

## Lessons Learned

- Thorough enumeration is essential for identifying potential attack vectors.
- Authentication mechanisms should be evaluated carefully.
- Information disclosure can contribute to larger security compromises.
- Improper privilege management can significantly increase the impact of an initial compromise.
- Manual enumeration remains important alongside automated security tools.

---

## Skills Practiced

- Network reconnaissance
- Web application enumeration
- Service enumeration
- Authentication security assessment
- Vulnerability identification
- Linux system enumeration
- Privilege escalation methodology
- Technical documentation

---

## Personal Reflection

Year of the Pig reinforced the importance of patience and attention to detail during penetration testing. The challenge encouraged me to investigate available information carefully and consider how different security weaknesses could be connected.

Completing this room helped me develop a more systematic approach to enumeration and improved my ability to recognize potential security misconfigurations. It also strengthened my confidence when approaching unfamiliar targets independently.
