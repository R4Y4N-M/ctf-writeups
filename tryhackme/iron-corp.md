# Iron Corp – TryHackMe

## Machine Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Iron Corp |
| Type | Penetration Testing |
| Status | Completed |
| Completion Date | December 2026 |

---

## Objective

The objective of this room was to identify security weaknesses within the target environment, obtain initial access, and investigate privilege escalation opportunities.

---

## Tools Used

- Nmap — Network and service enumeration
- Linux Terminal — Command-line operations
- Burp suite
---

## Enumeration

### Nmap

Initial network enumeration was performed to identify the target's attack surface.

Example command:

```bash
nmap -sC -sV TARGET_IP
```

The enumeration phase focused on identifying exposed services, potential entry points, and insecure configurations.

### Service Enumeration

Further investigation focused on available services, authentication mechanisms, and accessible resources that could contribute to identifying an attack path.

---

## Attack Path

The assessment followed a structured penetration testing methodology:

1. Network reconnaissance and service discovery.
2. Enumeration of accessible resources.
3. Identification of potential security weaknesses.
4. Initial access assessment.
5. Local system enumeration.
6. Privilege escalation assessment.

---

## Post-Exploitation

Following initial access, further investigation focused on system permissions, accessible resources, user privileges, and potential privilege escalation vectors.

The assessment demonstrated the importance of investigating security configurations and understanding privilege boundaries.

---

## Lessons Learned

- Thorough enumeration is essential before attempting exploitation.
- Security misconfigurations can contribute to larger attack chains.
- Authentication and access control mechanisms require careful investigation.
- Privilege management is essential for preventing system compromise.
- Maintaining structured documentation improves penetration testing efficiency.

---

## Skills Practiced

- Network reconnaissance
- Service enumeration
- Vulnerability assessment
- Authentication analysis
- Access control analysis
- Post-exploitation enumeration
- Privilege escalation methodology
- Technical documentation

---

## Personal Reflection

Iron Corp challenged me to approach an unfamiliar environment systematically and connect information gathered throughout different stages of the assessment.

The room strengthened my analytical thinking, enumeration methodology, and ability to investigate potential security weaknesses. It also reinforced the importance of understanding how individual misconfigurations can contribute to a broader security compromise.
