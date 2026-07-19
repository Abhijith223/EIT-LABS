# Lab 4 — DNS Configuration

## Objective

Verify the forward zone, add host records, create the reverse lookup zone, and confirm both directions resolve.

## Prerequisites

- Module 3 complete

## Estimated time

30 minutes

## Steps

### 1. Confirm the forward lookup zone was created during promotion.

```
Get-DnsServerZone -Name majorproject.local
```

!!! success "Expected result"
    ZoneName majorproject.local, ZoneType Primary, IsDsIntegrated True

### 2. Add an A-record for the Linux node, with its matching PTR.

```
Add-DnsServerResourceRecordA -ZoneName majorproject.local -Name linux-server -IPv4Address 192.168.5.130 -CreatePtr
```

!!! success "Expected result"
    Returns to the prompt with no error.

### 3. Create the reverse lookup zone so PTR queries resolve.

```
Add-DnsServerPrimaryZone -NetworkID 192.168.5.0/24 -ReplicationScope Domain
```

!!! success "Expected result"
    Zone 5.168.192.in-addr.arpa created.

### 4. Test forward resolution from a client.

```
nslookup linux-server.majorproject.local
```

!!! success "Expected result"
    Name: linux-server.majorproject.local
    Address: 192.168.5.130

## Verification

```
nslookup linux-server
```

??? success "Expected output"
    Address: 192.168.5.130

## Troubleshooting

!!! failure "nslookup reports 'Server: UnKnown'"
    Cosmetic. No reverse zone covers the DNS server's own address. Create the reverse zone to clear it.

!!! failure "DNS queries time out from another VM but work locally"
    Check the Windows Firewall on the DNS server permits UDP and TCP port 53 from the lab subnet.

---

**Next:** [Lesson 5](../m05/lesson.md)
