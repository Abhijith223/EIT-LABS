# Lab 8 — Ubuntu Server Installation

## Objective

Install Ubuntu Server 24.04 with an LVM disk layout and confirm SSH is available.

## Prerequisites

- Modules 1–2 complete
- Ubuntu Server 24.04 ISO available

## Estimated time

45 minutes

## Steps

### 1. Install Ubuntu Server 24.04 with a guided LVM layout on a 40 GB disk.

```
Installer → Storage → 'Use an entire disk' + 'Set up this disk as an LVM group'
```

!!! success "Expected result"
    The installer summary lists an LVM volume group on the 40 GB disk.

### 2. Confirm the LVM layout after first boot.

```
lsblk
```

!!! success "Expected result"
    ubuntu--vg-ubuntu--lv listed under the 40G disk.

### 3. Confirm OpenSSH is installed.

```
systemctl status ssh
```

!!! success "Expected result"
    Active: active (running)

### 4. Confirm the SSH port is open.

```
ss -tlnp | grep :22
```

!!! success "Expected result"
    LISTEN 0 128 0.0.0.0:22

## Verification

```
systemctl status ssh
```

??? success "Expected output"
    active (running), or a listening socket on port 22.

## Troubleshooting

!!! failure "SSH shows 'disabled' in the unit state"
    Run `sudo systemctl enable --now ssh` to enable it explicitly.

!!! failure "The installer cannot reach the mirror"
    Attach a NAT or bridged adapter for the installation, then switch to the isolated network afterwards.

---

**Next:** [Lesson 9](../m09/lesson.md)
