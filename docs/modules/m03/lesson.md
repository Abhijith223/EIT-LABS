# Lesson 3 — Active Directory

!!! abstract "Why this matters"
    Active Directory is the identity backbone of most enterprise Windows estates. Almost every later module depends on this one working.

## The core concept

**Active Directory Domain Services** is a directory: a hierarchical database of users, computers, and groups, combined with the authentication services that validate them. Promoting a server to a **domain controller** creates a domain (here `majorproject.local`) and installs the services that hold and replicate that database. AD depends fundamentally on DNS, which is why the DNS role is installed alongside it.

### An analogy

A domain controller is the passport office for your network. It issues the credentials, holds the authoritative record of who exists, and every checkpoint asks it to confirm identity rather than deciding for itself.

## Worked example

When you promote a server with `Install-ADDSForest`, it creates the forest root domain, installs a DNS zone for it, registers dozens of SRV records that clients use to *find* the domain controller, and reboots. Those SRV records are why domain join works by name alone — clients query DNS for `_ldap._tcp.<domain>` to locate a DC.

!!! example "From this project"
    A `.local` suffix is used here deliberately for an isolated lab. In production it is discouraged because `.local` collides with multicast DNS; a subdomain of a domain you own (for example `ad.example.com`) is preferred.

## Common misconceptions

!!! failure "“AD and DNS are separate concerns”"
    AD cannot function without DNS. Clients locate domain controllers exclusively through DNS SRV records.

!!! failure "“The domain administrator is a local administrator everywhere”"
    Domain Admins are added to the local Administrators group on members by default, but these remain distinct security principals.

!!! failure "“One domain controller is enough”"
    Acceptable in a lab; in production a single DC is a single point of failure for all authentication.

## Check your understanding

??? question "1. What is a forest, and how does it relate to a domain?"
    A forest is the outermost security boundary and may contain one or more domains sharing a schema and global catalog.

??? question "2. Why is the DNS role installed with AD DS?"
    Because clients locate domain controllers via DNS SRV records; without DNS, domain join and authentication fail.

??? question "3. What is the DSRM password used for?"
    Directory Services Restore Mode — recovering or repairing the AD database when the directory service cannot start normally.

??? question "4. Which command confirms the domain is running after promotion?"
    `Get-ADDomain`, which returns the DNSRoot and domain functional level.

??? question "5. Why is `.local` avoided in production?"
    It conflicts with multicast DNS (mDNS/Bonjour) and can cause name resolution ambiguity.

---

**Next:** [Lab 3 — Promote the Domain Controller](lab.md)
