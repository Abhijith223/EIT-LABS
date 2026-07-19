# Lesson 7 — Time and Kerberos

!!! abstract "Why this matters"
    Kerberos rejects authentication when clocks disagree by more than five minutes. Time is not housekeeping here — it is a hard dependency.

## The core concept

**Kerberos** authenticates using time-stamped tickets to prevent replay attacks. If a client's clock falls outside the permitted skew, the ticket is considered invalid and authentication fails — usually with an unhelpful error about permissions. In a domain, the PDC emulator is the authoritative time source and members synchronise from the **domain hierarchy**.

### An analogy

A Kerberos ticket is a concert ticket printed with a time. If the doorman's watch says a different hour, they will turn you away — not because the ticket is fake, but because they cannot agree it is currently valid.

## Worked example

On an isolated network the domain controller cannot reach an external NTP server, so `w32tm /resync` fails with “no time data was available”. The correct approach is to set the DC's clock manually and declare it reliable with `/syncfromflags:NO /reliable:yes`, then have members sync from the domain hierarchy.

!!! example "From this project"
    In this project the Jumphost and domain controller drifted roughly fifteen hours apart. The root cause was the host laptop suspending, which freezes guest clocks; VMware Tools time synchronisation was also competing with the configuration. Disabling host time sync and making the DC authoritative resolved it.

## Common misconceptions

!!! failure "“Time drift only affects log timestamps”"
    It breaks Kerberos entirely, which breaks domain logon, Group Policy, and file share access.

!!! failure "“VMware Tools time sync is always helpful”"
    In a domain it competes with the domain hierarchy and can pull guests away from the DC.

!!! failure "“Any public NTP server will do for the DC”"
    Only if it is reachable. On an isolated segment the DC must be its own authority.

## Check your understanding

??? question "1. What is the default maximum Kerberos clock skew?"
    Five minutes.

??? question "2. Which domain controller role is the authoritative time source?"
    The PDC emulator of the forest root domain.

??? question "3. Why does `w32tm /resync` fail on an isolated network?"
    The configured external time source is unreachable, so no time data can be obtained.

??? question "4. How do domain members obtain time?"
    From the domain hierarchy, configured with `/syncfromflags:domhier`.

??? question "5. Why disable VMware Tools time synchronisation on domain members?"
    To prevent the host clock overriding domain-supplied time and reintroducing skew.

---

**Next:** [Lab 7 — NTP and Time Synchronisation](lab.md)
