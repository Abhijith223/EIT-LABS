# Lab 3 — Promote the Domain Controller

## Objective

Install the AD DS and DNS roles and promote the server to a domain controller for a new forest.

## Prerequisites

- Modules 1–2 complete
- Windows Server 2022 installed with a static IP of 192.168.5.2

## Estimated time

45 minutes

## Steps

### 1. Install the AD DS and DNS Server roles.

```
Install-WindowsFeature AD-Domain-Services,DNS -IncludeManagementTools
```

!!! success "Expected result"
    Success : True   Exit Code : Success

### 2. Promote the server to a domain controller for a new forest.

```
Install-ADDSForest -DomainName majorproject.local -InstallDns
```

!!! success "Expected result"
    Prompts for a DSRM password, then reboots automatically.

### 3. After the reboot, confirm the domain is running.

```
Get-ADDomain | Select-Object DNSRoot,DomainMode
```

!!! success "Expected result"
    DNSRoot : majorproject.local

## Verification

```
nslookup majorproject.local
```

??? success "Expected output"
    Address: 192.168.5.2

## Troubleshooting

!!! failure "Promotion fails complaining about the static address"
    A domain controller requires a static IP. Set 192.168.5.2 manually before promoting.

!!! failure "Clients cannot find the domain after promotion"
    Confirm the client's DNS server is set to 192.168.5.2 — not the router, and not a public resolver.

---

**Next:** [Lesson 4](../m04/lesson.md)
