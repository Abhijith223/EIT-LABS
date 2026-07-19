# Lesson 11 — Linux Domain Authentication

!!! abstract "Why this matters"
    This is the capstone of the course: one identity, one password, authenticating across both Windows and Linux. It is the single most valuable skill in this curriculum.

## The core concept

**SSSD (System Security Services Daemon)** is the Linux client that talks to Active Directory, retrieving identity and authentication data and caching it for offline use. **realmd** orchestrates the join, driving `adcli` and Kerberos and writing the SSSD configuration. AD assigns Windows SIDs rather than POSIX UIDs, so SSSD performs **ID mapping**, deterministically deriving a UID from each SID so the same user receives the same UID on every joined host.

### An analogy

SSSD is a translator embedded in the Linux host. Active Directory speaks in SIDs and Kerberos tickets; Linux expects UIDs and PAM. SSSD sits between them, translating in both directions and remembering recent conversations so it keeps working if the line drops.

## Worked example

After `realm join`, `id Administrator@majorproject.local` returns a UID such as 13400500 together with domain group memberships. That single command proves the whole chain: DNS found the DC, Kerberos authenticated the machine, and SSSD mapped a directory identity to a POSIX one.

!!! example "From this project"
    Two prerequisites cause most failures. Clock skew beyond five minutes makes the join fail with a misleading permissions error. Missing DNS SRV records make realm discovery fail entirely. Both were verified explicitly before the join succeeded in this project.

## Common misconceptions

!!! failure "“Joining Linux to AD requires Samba as a file server”"
    No — `samba-common-bin` supplies helper utilities, but no file sharing service is involved.

!!! failure "“After joining, only administrators can log in”"
    By default every domain user can. Access must be restricted deliberately with `realm permit`.

!!! failure "“SSSD needs constant contact with the DC”"
    It caches credentials, so previously authenticated users can log in while the DC is unreachable.

## Check your understanding

??? question "1. What does SSSD do that PAM alone cannot?"
    It retrieves identity and authentication data from a remote directory and caches it, providing NSS and PAM integration for AD accounts.

??? question "2. Why is ID mapping necessary?"
    Active Directory issues SIDs while POSIX requires numeric UIDs and GIDs; SSSD derives one deterministically from the other.

??? question "3. Which two prerequisites most commonly cause a join to fail?"
    Clock skew greater than five minutes, and missing or unreachable DNS SRV records.

??? question "4. What does `use_fully_qualified_names = False` change?"
    It allows logging in as `Administrator` rather than `Administrator@majorproject.local`.

??? question "5. How do you restrict which domain users may log in?"
    `realm deny --all` followed by `realm permit` for specific users or groups.

---

**Next:** [Lab 11 — Joining Linux to Active Directory with SSSD](lab.md)
