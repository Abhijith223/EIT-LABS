# Lab Architecture

## Network topology

The lab uses two virtual networks. Only the Jumphost touches both.

```
                    Home network (192.168.0.0/24)
                              |
                        [ bridged ]
                              |
                    +---------------------+
                    |      Jumphost       |  192.168.5.3
                    |   Windows 11 Pro    |  (dual-homed)
                    +---------------------+
                              |
        ==================== VMnet1 (host-only) ====================
                    192.168.5.0/24  |  no DHCP, no internet
                              |
        +---------------------+---------------------+
        |                     |                     |
+---------------+   +------------------+   +------------------+
|  Windows AD   |   |  Windows Node    |   |   Linux Node     |
| Server 2022   |   |  Windows 11 Pro  |   | Ubuntu 24.04     |
| 192.168.5.2   |   |  192.168.5.4     |   | 192.168.5.130    |
| AD DS + DNS   |   |  domain-joined   |   | SSSD domain-join |
+---------------+   +------------------+   +------------------+
```

## Addressing

| Address | Assignment |
| --- | --- |
| 192.168.5.1 | Default gateway (VMnet1 host adapter) |
| 192.168.5.2 | Windows AD / DNS server |
| 192.168.5.3 | Jumphost, VMnet1 interface |
| 192.168.5.4 | Windows Node |
| 192.168.5.130 | Linux Node |

DHCP is deliberately disabled on VMnet1. Every machine is addressed statically so
that the domain controller's address \u2014 which every client depends on for DNS \u2014
can never change.

## Design decisions

**Why host-only rather than NAT for internal machines?**
Host-only has no route off the machine at all. This forces the Jumphost pattern
rather than allowing it to be bypassed, and it accurately models an air-gapped or
tightly segmented enterprise network.

**Why is only the Jumphost dual-homed?**
Because the entire point of a bastion host is that it is the *single* controlled
entry point. If every machine had an external adapter, there would be no
segmentation to teach.

**Why `.local` as the domain suffix?**
It is convenient for an isolated lab. In production it is discouraged, since
`.local` collides with multicast DNS. A subdomain of a domain you own, such as
`ad.example.com`, is the recommended production choice.

**Why static addressing throughout?**
A domain controller whose IP changes breaks DNS resolution for every client
configured to use it. Servers get static addresses; this is standard practice.

## Resource planning

The reference build ran on a laptop with 16 GB RAM and an AMD Ryzen 7000 series
processor. Running all four machines simultaneously is possible but tight. If the
host begins swapping, or virtual machines terminate unexpectedly with Kernel-Power
Event ID 41 in the Windows event log, shut down the Windows Node while working on
other modules.

Disable host sleep and hibernation before running the lab for any length of time.
A suspended host freezes guest clocks, which silently breaks Kerberos.
