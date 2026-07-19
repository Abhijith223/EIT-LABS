# Lab 6 — Domain Join (Windows Node)

## Objective

Generalise the cloned workstation to obtain a unique SID, then join it to the domain and verify membership.

## Prerequisites

- Modules 1–5 complete
- A cloned Windows 11 Pro VM at 192.168.5.4

## Estimated time

45 minutes

## Steps

### 1. Generalise the cloned VM so it receives a unique SID.

```
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /reboot
```

!!! success "Expected result"
    The VM reboots into out-of-box setup with a new SID.

### 2. Confirm the SID is now unique.

```
whoami /user
```

!!! success "Expected result"
    The SID differs from that of the source VM.

### 3. Join the machine to the domain.

```
Add-Computer -DomainName majorproject.local -Credential majorproject\Administrator -Restart
```

!!! success "Expected result"
    Prompts for the password, then reboots.

### 4. Verify domain membership after the reboot.

```
whoami
```

!!! success "Expected result"
    majorproject\administrator

## Verification

```
systeminfo | findstr /B /C:"Domain"
```

??? success "Expected output"
    Domain: majorproject.local

## Troubleshooting

!!! failure "Join fails with a DNS error"
    The client's DNS server must be the domain controller (192.168.5.2), not the router.

!!! failure "Join fails citing a duplicate name or SID"
    The VM was cloned without sysprep. Generalise it and retry.

---

**Next:** [Lesson 7](../m07/lesson.md)
