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

Guide

Work through these in order. Each one is a standalone page.

#	Step	What you'll do
1	Proxmox install & isolated lab network	Install the hypervisor, create the air-gapped vmbr1 bridge
2	Wazuh all-in-one install	Deploy the SIEM, confirm the dashboard loads
3	Enrolling endpoints	Install the Wazuh agent, triage your first alerts
4	Metasploitable 2 import & syslog forwarding	Add a vulnerable Linux target that can't run an agent
5	Attack & detect scenarios	Run attacks from Kali, find them in Wazuh

Example incident reports from my own runs live in incidents/ — use them as a template for documenting yours.

# What you'll need

I am using a spare PC I had to host this homelab.

Specs:

Intel Core i5 10400F
32GB DDR4
500GB SATA SSD


