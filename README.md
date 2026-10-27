# Theo Panella

**Computer Science student** · Infrastructure, Security & Automation · Limeira, São Paulo

No one love's more security automation than me 🤓☝️

---

## Projects

**[MiniMim - Log Collection Agent](https://github.com/Theo-Panella/MiniMim)**  
Lightweight Python log agent built for high-throughput collection. Uses inotify for real-time file watching with inode-based offset tracking to survive logrotate, rule dispatch by `program_name` from YAML-compiled rulesets, and batched delivery with retry/.  
`Python` `inotify` `YAML` `MITRE ATT&CK`

**[BastionHost_AWS - Infrastructure as Code & Secure Network Lab](https://github.com/Theo-Panella/BastionHost_AWS)**  
Terraform-provisioned AWS VPC segmented into three /26 subnets, with a public Bastion, a private application host and an adversarial instance used to empirically validate isolation. Dual-layer defense with Security Groups and stateless NACLs. CI/CD via GitHub Actions using OIDC/STS keyless authentication, S3 remote backend and Trivy IaC scanning with SARIF output to the GitHub Security tab.  
`Terraform` `AWS VPC` `IaC` `GitHub Actions` `OIDC/STS` `Trivy` `NACLs` `Security Groups`

**[UNIP-Killer - Evil Twin Captive Portal Demo](https://github.com/Theo-Panella/Unip-Killer)**  
Custom ESP32 (Cheap Yellow Display) firmware built from scratch for a UNIP Linux Day event, demonstrating Evil Twin / captive-portal phishing in a controlled lab. Catch-all internal DNS redirects any domain to an on-device web server serving a fake login page; a deliberately alarming SSID (`REDE_INSEGURA_NAO_CONECTE`) keeps it a demo, not an actual trap. Captured input stays in RAM only, never persisted to flash, EEPROM or SD.  
`C++` `Arduino` `ESP32` `Wi-Fi AP` `DNS` `HTTP` `Social Engineering`

---

## Stack

| Area | Tools |
|------|-------|
| Cloud | AWS (EC2, VPC, S3, IAM, Security Groups) · GCP |
| IaC & Automation | Terraform · Ansible · Ansible Vault |
| Security | SIEM · Ethical Hacking · Burp Suite · Nmap · Wireshark |
| Languages | Python · Bash · JavaScript · Java |
| OS & Networking | Linux · TCP/IP · Routing · Firewall |

---

## Background

- IT Intern @ **Receita Federal do Brasil** — network monitoring, fault diagnosis, infrastructure support (Jul 2024 - Nov 2025)
- IT Intern @ **Stampline Metais Estampados** — legacy-to-modern infrastructure migration (Dec 2025 - present)
- Electronics Technician — ETEC Trajano Camargo (2023)
- B.Sc. Computer Science — UNIP Limeira (expected 2027)

---

📧 panellatheo@gmail.com · [LinkedIn](https://www.linkedin.com/in/theo-panella-b079a4201) · Limeira, São Paulo
