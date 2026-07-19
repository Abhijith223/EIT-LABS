# Lesson 5 — Remote Access

!!! abstract "Why this matters"
    The Jumphost pattern is one of the most widely deployed access controls in enterprise IT. Learning it here means recognising it everywhere later.

## The core concept

A **Jumphost** (or bastion host) is the single machine permitted to bridge two security zones. All administrative access to the protected zone flows through it. In this lab the Jumphost is dual-homed: a bridged adapter faces the home network, and a VMnet1 adapter faces the isolated servers. **RDP** provides the graphical session into it.

### An analogy

An airport has one security checkpoint. You do not walk from the car park directly onto the aircraft; you pass through a single controlled point where you are identified and screened. The Jumphost is that checkpoint.

## Worked example

Windows 11 **Home** cannot accept inbound RDP connections and cannot join a domain — both are Pro-only capabilities. Rather than reinstalling, the edition can be switched in place with `changepk.exe` and a generic Pro key, triggering an edition upgrade without touching installed applications.

!!! example "From this project"
    This was encountered directly in this project: the cloned Jumphost ran Windows 11 Home, and both domain join and RDP were unavailable until the edition was upgraded.

## Common misconceptions

!!! failure "“RDP is enabled by default on Windows”"
    Inbound RDP is disabled by default and must be explicitly enabled.

!!! failure "“A Jumphost is just a convenience”"
    It is a security control: it reduces the attack surface to a single monitored, hardened entry point.

!!! failure "“An edition upgrade wipes the machine”"
    `changepk.exe` performs an in-place edition switch; applications and data remain.

## Check your understanding

??? question "1. Why must the Jumphost have two network adapters?"
    To bridge two zones — one adapter on the external network and one on the isolated internal segment.

??? question "2. Which Windows 11 edition is required for domain join and inbound RDP?"
    Pro (or Enterprise); Home supports neither.

??? question "3. Which TCP port does RDP listen on by default?"
    3389.

??? question "4. What is the security advantage of the Jumphost model?"
    Only one host is exposed externally, so monitoring, patching, and hardening concentrate on a single controlled entry point.

??? question "5. How can you confirm the RDP listener is active?"
    `netstat -an | findstr :3389` should show 0.0.0.0:3389 LISTENING.

---

**Next:** [Lab 5 — Jumphost and RDP](lab.md)
