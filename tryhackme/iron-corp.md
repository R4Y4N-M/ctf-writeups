# Iron Corp – TryHackMe

## Machine Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Machine | Iron Corp |
| Assessment | Black Box |
| Status | Completed |
| Completion Date | December 2026 |

---

## Objective

The objective of this challenge was to enumerate the target environment, identify security weaknesses, obtain initial access, and achieve elevated privileges within an authorized penetration testing laboratory.

---

## Enumeration

The assessment began with identifying the target's attack surface and investigating available network services.

The enumeration phase focused on identifying potential entry points, accessible resources, authentication mechanisms, and security misconfigurations.

### Network Scanning

```bash
nmap -sC -sV TARGET_IP
```

Network enumeration provides information about exposed ports, running services, and service versions.

### Service Enumeration

Further investigation of the identified services was conducted to determine potential security weaknesses and opportunities for initial access.

---

## Initial Access

Information gathered during enumeration was analyzed to identify a suitable entry point into the target environment.

The initial access phase demonstrated the importance of understanding exposed services and their associated security configurations before attempting exploitation.

---

## Post-Exploitation

Following initial access, further enumeration focused on understanding the target environment and identifying potential privilege escalation opportunities.

Areas of interest included:

- User accounts and permissions
- System configurations
- Accessible files and directories
- Running services
- Authentication mechanisms
- Privilege boundaries

---

## Privilege Escalation

The privilege escalation phase focused on identifying weaknesses that could allow a lower-privileged account to obtain elevated access.

This stage highlighted the importance of proper access control and the principle of least privilege.

---

## Lessons Learned

- Thorough enumeration is essential for identifying potential attack paths.
- Individual security weaknesses can contribute to a larger system compromise.
- Understanding permissions is important during post-exploitation.
- Systematic investigation is more effective than relying exclusively on automated tools.
- Accurate documentation improves the quality of penetration testing assessments.

---

## Skills Practiced

- Network reconnaissance
- Service enumeration
- Vulnerability assessment
- Access control analysis
- Post-exploitation enumeration
- Privilege escalation methodology
- Technical documentation

---

## Personal Reflection

Iron Corp helped me further develop my penetration testing methodology and reinforced the importance of maintaining a structured approach when investigating unfamiliar environments.

Completing this challenge strengthened my ability to connect information gathered during different stages of an assessment and improved my understanding of how security misconfigurations can contribute to system compromise.

This room represents another step toward developing the practical skills required for professional penetration testing.
