# proxmox-siem-homelab

A step-by-step guide to building a self-hosted SOC (Security Operations Center) lab on Proxmox. You'll stand up Wazuh (a free, open-source SIEM), enroll endpoints, run attacks against isolated vulnerable VMs, and detect them in the SIEM.

This started as my own learning project. I'm writing it up so anyone can follow the same path from bare metal to a working detection lab.

[!NOTE] Every attack in this guide is performed only against virtual machines you own, on an isolated network with no route to your home LAN or the internet. Keep it that way.

# Who this is for

Anyone trying to break into a SOC analyst, security analyst, or blue-team role who learns best by doing. You don't need prior Proxmox or Wazuh experience. Basic Linux command-line comfort helps, but I am going to try to keep it as simple as possible (even my grandma could do it..?)

# What you'll end up with

- A proxmox hypervisor running an isolated lab network
- A working Wazuh SIEM collecting logs from real endpoints
- Vulnerable target VMs (Metasploitable, Windows) to attack
- Kali Linux to attack them with
- A repeateable attack -> detect -> document workflow, with example incident reports.

# Guide

Work through these in order. 

| # | Step | What you'll do |
|---|---|---|
| 1 | [Proxmox install & isolated lab network](docs/01-proxmox-network.md) | Install the hypervisor, create the air-gapped `vmbr1` bridge |
| 2 | [Wazuh all-in-one install](docs/02-wazuh-install.md) | Deploy the SIEM, confirm the dashboard loads |
| 3 | [Enrolling endpoints](docs/03-endpoint-agents.md) | Install the Wazuh agent, triage your first alerts |
| 4 | [Metasploitable 2 import & syslog forwarding](docs/04-metasploitable.md) | Add a vulnerable Linux target that can't run an agent |
| 5 | [Attack & detect scenarios](docs/05-scenarios.md) | Run attacks from Kali, find them in Wazuh |

# What you'll need

I am using a spare PC I had to host this homelab.

## Hardware

| Component | Spec | Notes |
|---|---|---|
| CPU | Intel Core i5-10400F (6c/12t) | Any 4+ core CPU with virtualization support works |
| RAM | 32 GB DDR4 | 16 GB is a workable minimum if you run VMs one at a time |
| Storage | 500 GB SATA SSD | 250 GB is enough to start |

You will also need a spare flash drive to install Proxmox on the PC you'll be using.

## Virtual machines

| VM | Role | vCPU | RAM | Network |
|---|---|---|---|---|
| Wazuh (Ubuntu 24.04) | SIEM | 4 | 8 GB | vmbr0 + vmbr1 |
| Kali Linux | Attacker | 2 | 4 GB | vmbr1 |
| Metasploitable 2 | Vulnerable Linux target | 1 | 512 MB | vmbr1 |
| Windows (optional) | AD domain controller + workstation | 2 each | 4 GB each | vmbr1 |


