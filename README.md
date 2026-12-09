**Computer Science student** · Infrastructure, Security & Automation · Limeira, São Paulo

No one loves security automation more than me 🤓☝️

---

## Log Pipeline

Two projects that work together: an endpoint agent that filters logs at the source, and an API that authenticates them and hands them to RabbitMQ.

```mermaid
flowchart LR
    A["Log files"] --> B["MiniMim<br/>(endpoint agent)"] -- "batch + HMAC" --> C["LogRelay<br/>(FastAPI)"] -- AMQP --> D["RabbitMQ"]
```

Measured end to end in Docker: **~40,900 logs/s** from the agent to RabbitMQ, and **100k logs/s sustained** on the API alone (30 million logs in 5 minutes, zero lost).

**[MiniMim - Log Triage Agent](https://github.com/Theo-Panella/MiniMim)**  
Lightweight Python agent that runs on the endpoint and only ships what matters. Watches log directories in real time with watchdog, matches each new line against per-service regex rules from a YAML file (most specific rule wins) and sends matches in batches. Resumes from its last read position with atomic offset writes, handles file truncation and keeps failed batches locally for later resend. Includes an interactive CLI setup and CodeQL scanning.  
`Python` `watchdog` `Regex` `YAML` `Docker` `CodeQL`

**[LogRelay - Log Ingestion API](https://github.com/Theo-Panella/LogRelay)**  
FastAPI relay that receives log batches from MiniMim (or any HTTP client), authenticates them with HMAC-SHA256 signatures plus timestamp replay protection, and publishes them to RabbitMQ in the background, one exchange per service. Sustains 100k logs/s on a single process and worker.  
`Python` `FastAPI` `RabbitMQ` `AMQP` `HMAC-SHA256` `Docker`

---

## Projects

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
| IaC & Automation | Terraform · Ansible · Ansible Vault · GitHub Actions · Docker |
| Security | SIEM · Ethical Hacking · Kali Linux · Burp Suite · Nmap · Medusa · Wireshark · Trivy · CodeQL |
| Backend & Messaging | FastAPI · Flask · RabbitMQ · SQLite |
| Languages | Python · Bash · C++  |
| OS & Networking | Linux · TCP/IP · Routing · Firewall |

---

## Background

- IT Intern @ **Receita Federal do Brasil** — network monitoring, fault diagnosis, infrastructure support (Jul 2024 - Nov 2025)
- IT Intern @ **Stampline Metais Estampados** — legacy-to-modern infrastructure migration (Dec 2025 - present)
- Electronics Technician — ETEC Trajano Camargo (2023)
- B.Sc. Computer Science — UNIP Limeira (expected 2027)

---

📧 panellatheo@gmail.com · [LinkedIn](https://www.linkedin.com/in/theo-panella-b079a4201) · Limeira, São Paulo
