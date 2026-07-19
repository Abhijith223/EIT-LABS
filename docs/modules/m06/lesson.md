# Lesson 6 — Domain Membership

!!! abstract "Why this matters"
    Joining a machine to a domain is the moment it stops being independently managed and starts obeying central identity and policy.

## The core concept

Domain join creates a **computer object** in the directory and establishes a shared secret between machine and domain. Every Windows installation has a unique **Security Identifier (SID)**; cloning a VM copies that SID, which causes conflicts. `sysprep /generalize` strips machine-specific identifiers so a new SID is generated on next boot.

### An analogy

Cloning a VM without sysprep is like photocopying someone's passport and expecting immigration to accept both travellers. The document looks valid, but two people cannot share one identity.

## Worked example

After `Add-Computer -DomainName majorproject.local -Restart`, the machine reboots and you can log in as `majorproject\Administrator`. `whoami` then returns the domain-qualified name rather than a local account, confirming the change.

!!! example "From this project"
    The Windows Node in this lab was created by cloning the Jumphost, so it initially shared the same SID. Running sysprep with the Generalise option before joining avoided a domain-join conflict.

## Common misconceptions

!!! failure "“Renaming a cloned VM changes its SID”"
    It does not. Only sysprep generalisation, or a fresh install, produces a new SID.

!!! failure "“Domain join needs Domain Admin rights”"
    Any account delegated the right to join computers can do it; Domain Admin is simply the common default.

!!! failure "“Domain accounts replace local accounts”"
    Local accounts still exist and remain a vital fallback if the domain is unreachable.

## Check your understanding

??? question "1. What is a SID and why must it be unique?"
    A Security Identifier uniquely identifies a security principal; duplicates cause authentication and domain membership conflicts.

??? question "2. Which sysprep option generates a new SID?"
    `/generalize`.

??? question "3. What object is created in AD when a computer joins the domain?"
    A computer object, along with a machine account password used to authenticate the computer itself.

??? question "4. How do you confirm domain membership from the command line?"
    `systeminfo | findstr /B /C:"Domain"`, or `whoami`, which returns a domain-qualified username.

??? question "5. Why keep a working local administrator account after joining?"
    So the machine remains accessible if the domain controller is unavailable or the trust relationship breaks.

---

**Next:** [Lab 6 — Domain Join (Windows Node)](lab.md)
