# Lab 9 — Static IP and SSH from the Jumphost

## Objective

Assign a permanent static address via netplan and establish SSH access from the Jumphost.

## Prerequisites

- Module 8 complete
- The Linux node attached to VMnet1

## Estimated time

30 minutes

## Steps

### 1. Edit the netplan configuration (a temporary 'ip addr add' will not survive reboot).

```
sudo nano /etc/netplan/50-cloud-init.yaml
```

!!! success "Expected result"
    File contains addresses: [192.168.5.130/24], nameservers 192.168.5.2, search majorproject.local.

### 2. Apply the configuration.

```
sudo netplan apply
```

!!! success "Expected result"
    No output. Errors here are almost always YAML indentation (use spaces, never tabs).

### 3. Verify the address was assigned.

```
ip addr show ens33
```

!!! success "Expected result"
    inet 192.168.5.130/24 brd 192.168.5.255 scope global ens33

### 4. Connect from the Jumphost.

```
ssh youruser@192.168.5.130
```

!!! success "Expected result"
    Ubuntu login banner followed by a shell prompt.

## Verification

```
ip addr show ens33
```

??? success "Expected output"
    inet 192.168.5.130/24 persists across a reboot.

## Troubleshooting

!!! failure "netplan apply reports a YAML parse error"
    Replace any tab characters with spaces and confirm the indentation is consistent.

!!! failure "The address reverts after reboot"
    cloud-init may be regenerating the file. Run `sudo touch /etc/cloud/cloud-init.disabled`.

---

**Next:** [Lesson 10](../m10/lesson.md)
