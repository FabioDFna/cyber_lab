# Cyber Security Lab

Personal hands-on lab for learning cyber security through isolated virtual machines, guided exercises and documented experiments.

> **Work in progress.** Exercises are performed only in my own isolated lab or on systems I am explicitly authorized to test.

## Focus areas

- Linux fundamentals and command-line practice
- Networking, packet analysis and traffic inspection
- Web application security
- Python scripts for lab automation and protocol experiments
- Firewall and network segmentation concepts
- Defensive thinking: understanding an attack in order to prevent, detect and mitigate it

## Lab environment

The lab runs locally in VMware and can include:

- **Kali Linux** as the analysis and testing machine
- **Lubuntu** as a general-purpose target system
- **Metasploitable** as an intentionally vulnerable training target
- **pfSense** for firewall and network-segmentation exercises

Virtual machines are kept on isolated lab networks unless an exercise explicitly requires a controlled connection.

## Safety rules

- Test only systems I own or have explicit permission to assess.
- Never publish credentials, tokens, private keys or personal data.
- Remove sensitive addresses, captures and configuration details before committing.
- Prefer reproducible notes, defensive conclusions and references to official documentation.
- Treat intentionally vulnerable systems as lab-only and never expose them to the internet.

## Planned structure

```text
cyber_lab/
├── linux/
├── networking/
├── packet-analysis/
├── python/
├── web-security/
└── writeups/
```

## Current status

This repository starts with the lab overview and safety rules. Sanitized exercises, scripts and write-ups will be added progressively as the learning path advances.

## Author

Fabio Di Fusco — Full-Stack Developer studying cyber security.
