# 🛡️ Santander Bootcamp Cibersegurança — Projetos Práticos (DIO)

![DIO](https://img.shields.io/badge/DIO-Santander_Bootcamp-EC0000?style=for-the-badge&logo=santander&logoColor=white)
![Cybersecurity](https://img.shields.io/badge/Foco-Cibersegurança_&_Hacking_Ético-0d1117?style=for-the-badge&logo=hackthebox&logoColor=9FEF00)
![Linux](https://img.shields.io/badge/Kali_&_Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

> **Aviso Ético:** Todos os laboratórios, varreduras, simulações de ataque e testes documentados neste repositório foram realizados **exclusivamente em ambientes virtuais isolados e controlados**, com finalidade estritamente educacional e defensiva.

---

## 🎯 Sobre este Repositório

Este repositório centraliza os **desafios práticos e *write-ups* técnicos** desenvolvidos ao longo do **Santander Bootcamp Cibersegurança do Zero à Prática** na [DIO](https://www.dio.me/).

Cada projeto segue uma abordagem completa (**Red Team + Blue Team**):
1. Arquitetura e isolamento de rede do laboratório;
2. Enumeração, testes controlados e validação manual de evidências;
3. Diagnóstico de falhas e proposta de **medidas de mitigação e hardening**.

---

## 📂 Projetos do Portfólio

| # | Projeto | Ferramentas & Conceitos | Status | Link |
|---|---------|-------------------------|--------|------|
| **01** | **Simulação de Ataques de Força Bruta & Password Spraying** | Kali Linux, Metasploitable 2, Nmap, Medusa, Hydra, `enum4linux`, `smbclient`, Hardening (FTP, Web/DVWA, SMB) | ✅ Concluído | [Acessar Write-up](./01-brute-force-medusa/README.md) |
| **02** | **Estudo Conceitual e Defesa contra Ameaças (Python)** | Python, `cryptography` (Fernet), `pynput`, IoCs e Defesa (*Blue Team*) | ✅ Concluído | [Acessar Documentação](./02-estudo-defensivo-malwares-python/README.md) |
| **03** | **GuardAI — Projeto Final** | IA aplicada à Cibersegurança | ⏳ Planejado | — |

---

## 🔬 Ambiente de Laboratório

Os testes práticos são conduzidos em infraestrutura própria de virtualização (**VirtualBox**):
* **Redes isoladas (`Host-Only`):** comunicação restrita entre máquinas virtuais de estudo, sem exposição de alvos vulneráveis na rede externa.
* **Ambiente Atacante (Red Team):** Kali Linux.
* **Ambientes Alvo / Defesa (Blue Team):** Metasploitable 2 e `LAB-SEC-01` (Ubuntu 24.04 LTS com hardening via UFW e auditoria de logs).

---

## 👤 Autor

**Arthur Lucas dos Santos Sousa**  
Engenharia da Computação | Técnico em Redes de Computadores | Cibersegurança  
[![GitHub](https://img.shields.io/badge/GitHub-ArthurSous4-181717?style=flat-square&logo=github)](https://github.com/ArthurSous4)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Arthur_Lucas-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/arthur-lucas-12b286195)
