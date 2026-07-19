# Lab 10 — Registering Linux in AD DNS

## Objective

Make the Linux node resolvable by name from the domain and connect to it by hostname.

## Prerequisites

- Modules 4 and 9 complete

## Estimated time

20 minutes

## Steps

### 1. Confirm the A record resolves from the Linux node.

```
nslookup majorproject.local
```

!!! success "Expected result"
    Name: majorproject.local
    Address: 192.168.5.2

### 2. Confirm the DNS search suffix is applied.

```
resolvectl status
```

!!! success "Expected result"
    DNS Servers: 192.168.5.2   DNS Domain: majorproject.local

### 3. Connect by hostname rather than IP address.

```
ssh youruser@linux-server
```

!!! success "Expected result"
    The connection succeeds, proving name resolution via AD DNS.

## Verification

```
nslookup linux-server.majorproject.local
```

??? success "Expected output"
    Address: 192.168.5.130

## Troubleshooting

!!! failure "The name resolves on Windows but not on Linux"
    Restart `systemd-resolved` to clear a cached negative response.

!!! failure "Short names do not resolve"
    Confirm the `search` directive is present in the netplan configuration and applied.

---

**Next:** [Lesson 11](../m11/lesson.md)
