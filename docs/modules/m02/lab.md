# Lab 2 — Virtual Networking

## Objective

Create an isolated host-only network for the lab, disable its DHCP service, and verify the host adapter is present on the correct subnet.

## Prerequisites

- Module 1 complete
- Virtual Network Editor run as administrator

## Estimated time

30 minutes

## Steps

### 1. Create the VMnet1 host-only network.

```
Virtual Network Editor → VMnet1 → Host-only → Subnet 192.168.5.0/24
```

!!! success "Expected result"
    VMnet1 listed as Host-only with subnet 192.168.5.0.

### 2. Disable DHCP on VMnet1 so all lab addressing is static.

```
Virtual Network Editor → VMnet1 → untick 'Use local DHCP service'
```

!!! success "Expected result"
    The DHCP column for VMnet1 shows '-' (disabled).

### 3. Verify the host received its VMnet1 adapter address.

```
ipconfig
```

!!! success "Expected result"
    VMware Network Adapter VMnet1 shows an IPv4 address in 192.168.5.0/24.

## Verification

```
ipconfig
```

??? success "Expected output"
    The VMnet1 adapter is present on the 192.168.5.0/24 subnet.

## Troubleshooting

!!! failure "The Wi-Fi adapter does not appear as a bridging target"
    Open Virtual Network Editor as administrator, click Change Settings, and force the VMware Bridge Protocol binding onto the wireless adapter.

!!! failure "Guests get no address on a NAT network"
    Check the VMware NAT Service and VMware DHCP Service are running on the host; if Disabled, set them to Manual and start them.

---

**Next:** [Lesson 3](../m03/lesson.md)
