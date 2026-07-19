# Lesson 2 — Networking

!!! abstract "Why this matters"
    Network design decides what can talk to what. Get this wrong and either nothing communicates, or everything is exposed — both of which are failures.

## The core concept

VMware offers three network modes. **Bridged** places the VM directly on the physical LAN with its own address from your router. **NAT** hides guests behind the host's address, giving outbound access but no inbound. **Host-only** creates an isolated segment with no route off the machine at all. This lab uses host-only (VMnet1) for the internal servers and a bridged adapter solely on the Jumphost, which is what creates the segmentation.

### An analogy

Host-only is a meeting room with no external doors: everyone inside can talk, nobody outside can walk in. The Jumphost is the single receptionist who has a door to the corridor *and* a door to the meeting room — all outside visitors must go through them.

## Worked example

With VMnet1 set to 192.168.5.0/24 and DHCP disabled, every machine must be addressed statically. The domain controller takes .2, the Jumphost .3, the Windows node .4, and the Linux node .130. Static addressing matters because a domain controller whose address changes breaks DNS for every client that points at it.

!!! example "From this project"
    Bridging to a Wi-Fi adapter proved unexpectedly difficult in this project: VMs failed to obtain addresses from the home router, and VMware would not list the Wi-Fi adapter in the Virtual Network Editor. The fix was to force the VMware Bridge Protocol binding onto the wireless adapter, restart the bridge service, and reset the Windows network stack with `netsh`.

## Common misconceptions

!!! failure "“Host-only means no networking at all”"
    It means no *external* routing. Guests on the same host-only segment communicate freely with each other and the host.

!!! failure "“NAT and bridged are interchangeable”"
    Bridged exposes the guest on the physical LAN with its own address; NAT does not accept inbound connections at all.

!!! failure "“Disabling DHCP breaks the network”"
    It only means addresses must be assigned manually, which is exactly what a server environment wants.

## Check your understanding

??? question "1. Why is DHCP disabled on VMnet1 in this lab?"
    So every server holds a predictable static address; a domain controller whose IP moves breaks DNS for all its clients.

??? question "2. Which machine has two network adapters, and why?"
    The Jumphost — one bridged adapter for external access and one on VMnet1 for the internal segment, making it the sole controlled entry point.

??? question "3. What is the security benefit of host-only networking here?"
    Internal servers cannot be reached from the home network or the internet, enforcing enterprise-style segmentation.

??? question "4. If a VM shows 'network cable unplugged', what should you check first?"
    That the virtual adapter is marked Connected and Connect at power on in VM Settings.

??? question "5. Why might VMware NAT stop working entirely?"
    The VMware NAT Service or VMware DHCP Service on the host has been stopped or disabled.

---

**Next:** [Lab 2 — Virtual Networking](lab.md)
