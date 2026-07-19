# Enterprise IT Administration Lab

A reproducible, **zero-cost** enterprise IT course you can run on a single laptop.

No cloud subscription. No server hardware. No licence fees. Everything here runs
in VMware Workstation Pro on commodity hardware, using freely available software.

---

## What you will build

By the end of this course you will have a working enterprise environment consisting
of four virtual machines:

| Machine | Operating system | Role |
| --- | --- | --- |
| **Windows AD** | Windows Server 2022 | Domain controller running AD DS and DNS for `majorproject.local` |
| **Jumphost** | Windows 11 Pro | Dual-homed bastion host \u2014 the only externally reachable machine |
| **Windows Node** | Windows 11 Pro | Domain-joined workstation, reachable by RDP from the Jumphost |
| **Linux Node** | Ubuntu Server 24.04 | Domain-joined via SSSD, authenticating with Active Directory credentials |

All internal machines sit on an isolated host-only network. Only the Jumphost is
exposed, which is what makes this a genuine enterprise access pattern rather than
a flat lab network.

---

## What you will learn

- Hypervisor configuration and virtual networking design
- Active Directory Domain Services and integrated DNS
- Forward and reverse DNS zones, and why reverse zones matter more than you think
- The Jumphost (bastion) security pattern with RDP and SSH
- Domain joining, SIDs, and why cloning a VM breaks it
- Kerberos time dependency and NTP in an isolated network
- Linux server administration, netplan, and persistent addressing
- **Cross-platform identity**: joining Linux to Active Directory with realmd and SSSD

---

## How the course is structured

Eleven modules, each in two parts:

- A **lesson** explaining the concept, with an analogy, a worked example, common
  misconceptions, and check-your-understanding questions.
- A **lab** with an objective, prerequisites, numbered steps, the **expected result
  for every command**, a final verification, and troubleshooting.

Every command and expected output in these labs comes from a working build, not from
documentation. The troubleshooting entries are real failures that occurred during
construction.

!!! tip "Start here"
    Open the [Interactive portal](portal.md) to track your progress through all
    46 steps, then begin with [Lesson 1](modules/m01/lesson.md).

---

## Requirements

- A 64-bit Windows host with virtualization enabled in BIOS/UEFI
- 16 GB RAM minimum (32 GB recommended if you want all four VMs comfortable)
- An SSD with roughly 200 GB free
- VMware Workstation Pro (free for personal use)
- Windows Server 2022 evaluation ISO and Ubuntu Server 24.04 LTS ISO

---

*Developed as part of the ICT3902C Capstone Project, Singapore Institute of Technology.*
