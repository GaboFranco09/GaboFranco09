<h1 align="left">Gabriel Franco</h1>

<p align="left">
<b>Information Systems Administration student</b> · Universidad Nacional de Colombia<br>
Networks · Linux · Security operations · IT management
</p>

> I build documented labs, automate what is repetitive, and publish what works and what does not.

---

## About me

I want to understand how technology works end to end: the network that carries the traffic, the systems that run the services, the controls that protect them, and the business decisions behind all of it. I learn by building labs, automating the repetitive parts with Python, and writing down what I did, what failed and why.

## What I am looking for

Junior roles or internships in **IT support, NOC, systems administration or SOC level 1**, part-time, hybrid or remote. My long-term interest is infrastructure and defensive security with a management layer (IT governance and audit).

## Featured project

### [Enterprise network management (FCAPS)](https://github.com/GaboFranco09/redes2-gestion-red-fcaps)

Group project for the course *Data Networks 2*: the network of a fictional hotel-booking company, organized under the FCAPS management model.

- **Hybrid lab:** a virtual core in GNS3 (a router and three layer-3 switches) plus a DMZ on real hardware (Cisco 2811, Catalyst 2960 and HP A5120).
- **Network design:** VLAN segmentation by department, OSPF, DHCP, NAT, per-zone ACLs and SSH v2.
- **Automation:** Python (Netmiko) and YAML apply the configuration to every device in a fixed order. Monitoring scripts with CSV export and email alerts are written and pending publication.
- **Engineering decision:** the emulated switch module does not support EtherChannel, so I documented the limitation and replaced it with a single L3 link plus dynamic routing.
- **Transparency:** the README lists the known issues (configuration drift between the script and the live ACLs, a bug in the OSPF wait logic) and what is not implemented (cloud link, accounting, automatic backups).

## Other work

- **tap&chew:** self-service ordering system for restaurants. The customer builds the order on a touchscreen, pays, and the kitchen receives it in real time (Python, SQL, Git).
- **Cobent:** co-founder of a university initiative with a team of six, exploring technology solutions for business processes. I led the team formation, the identification of the first problem and a strategic pivot after early validation. It is paused for academic reasons and is now exploring a cybersecurity proposal.

## Skills

| Hands-on (used in my projects) | Learning now |
|---|---|
| VLANs, trunking, inter-VLAN routing, OSPF, DHCP, NAT, ACLs | SIEM and alert triage (Wazuh) |
| Device hardening (SSH v2, local authentication) | Ansible and network automation at scale |
| Python with Netmiko and YAML | Mapping controls to ISO/IEC 27002 |
| Linux command line, Bash, Git and GitHub | Applied AI for security operations |
| GNS3, Packet Tracer, technical documentation | Linux server administration |

<p align="left">
<img src="https://img.shields.io/badge/Python-333333?style=for-the-badge&logo=python" />
<img src="https://img.shields.io/badge/Linux-333333?style=for-the-badge&logo=linux" />
<img src="https://img.shields.io/badge/Bash-333333?style=for-the-badge&logo=gnu-bash" />
<img src="https://img.shields.io/badge/Cisco-333333?style=for-the-badge&logo=cisco" />
<img src="https://img.shields.io/badge/Git-333333?style=for-the-badge&logo=git" />
<img src="https://img.shields.io/badge/GitHub-333333?style=for-the-badge&logo=github" />
</p>

## Certifications and training

| Item | Status |
|---|---|
| Cisco Networking Academy: CCNAv7 (Introduction to Networks; Switching, Routing and Wireless Essentials; Enterprise Networking, Security and Automation) | Courses completed |
| Cisco Networking Academy: Linux Essentials | Course completed |
| **CCNA v2.0** | In preparation (exam window 2027) |
| French B2 (Alliance Française) | Certified |
| English | B1+ today; IELTS planned |

## Roadmap (2026–2027)

| Repository | What it will show | Planned |
|---|---|---|
| Segmented network lab | VLANs, OSPF, NAT and ACLs built from scratch and documented | Dec–Jan |
| Linux server hardening | SSH keys, firewall, fail2ban, Nginx, DNS/DHCP, backups | Jan–Feb |
| Network automation | Configuration backups and VLAN provisioning with Python and Ansible | Mar–May |
| Mini SOC with Wazuh and a local LLM | Alert generation in an isolated lab and a measured evaluation of AI-assisted triage (academic project) | 2027 |
| Homelab risk management | Asset inventory, risk matrix and control mapping to ISO/IEC 27002 | Jul–Sep |

New projects include a `docs/` folder with architecture, procedures and a control-mapping table that only lists what has evidence.

## Languages

Spanish (native) · French (B2) · English (B1+, IELTS planned)

## Contact

[LinkedIn](https://www.linkedin.com/in/gabriel-eduardo-franco-obando)
Email: gabriel.franco.e@proton.me
