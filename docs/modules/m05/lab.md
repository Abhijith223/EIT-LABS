# Lab 5 — Jumphost and RDP

## Objective

Upgrade the Jumphost to Windows 11 Pro, enable Remote Desktop, and confirm inbound access from the home network.

## Prerequisites

- Modules 1–4 complete
- Jumphost VM created with both a bridged and a VMnet1 adapter

## Estimated time

45 minutes

## Steps

### 1. Upgrade Windows 11 Home to Pro (Home cannot domain-join or accept RDP).

```
changepk.exe   (enter the generic Pro key)
```

!!! success "Expected result"
    Windows restarts and reports edition Windows 11 Pro.

### 2. Verify the edition changed.

```
winver
```

!!! success "Expected result"
    The dialog shows 'Windows 11 Pro'.

### 3. Enable Remote Desktop.

```
Set-ItemProperty 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
```

!!! success "Expected result"
    No output; RDP now accepts inbound connections.

### 4. Confirm the RDP listener is up.

```
netstat -an | findstr :3389
```

!!! success "Expected result"
    TCP 0.0.0.0:3389   LISTENING

## Verification

```
RDP from a device on the home network
```

??? success "Expected output"
    Login succeeds as MAJORPROJECT\Administrator.

## Troubleshooting

!!! failure "RDP connects but immediately disconnects"
    Confirm the account has Remote Desktop logon rights and that Network Level Authentication settings match the client.

!!! failure "The Pro upgrade appears to hang"
    Edition switching can take several minutes and may reboot more than once. Do not power off mid-upgrade.

---

**Next:** [Lesson 6](../m06/lesson.md)
