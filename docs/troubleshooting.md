# Troubleshooting Index

Every failure below was encountered while building this lab. They are grouped by
symptom rather than by module, because that is how you will meet them.

---

## Networking

!!! failure "VM shows 'network cable unplugged'"
    The virtual adapter is disconnected. In VM Settings, tick **Connected** and
    **Connect at power on**. See [Lab 2](modules/m02/lab.md).

!!! failure "No DHCP address on a NAT network"
    The **VMware NAT Service** or **VMware DHCP Service** on the host is stopped or
    disabled. Open `services.msc`, set both to Manual, and start them. This is a
    common side effect of setting VMware services to demand start to fix host
    overheating.

!!! failure "Wi-Fi adapter missing from the Virtual Network Editor"
    Run the editor as administrator, click **Change Settings**, and force the
    VMware Bridge Protocol binding onto the wireless adapter. Restart the
    `vmnetbridge` service and reset the Windows network stack with
    `netsh int ip reset`.

!!! failure "Destination Host Unreachable between VMs"
    Confirm both machines are on the same virtual network (Custom: VMnet1), and
    that the target VM is actually powered on. An abruptly terminated VM produces
    exactly this symptom.

---

## DNS

!!! failure "nslookup times out and reports 'Server: UnKnown'"
    This is almost always a **reverse lookup with no reverse zone**, not a broken
    DNS service. `nslookup 192.168.5.2` asks for a PTR record; if no reverse zone
    exists, there is nothing to answer with. Test forward resolution instead with
    `nslookup majorproject.local`, and create the reverse zone to clear the banner.
    See [Lab 4](modules/m04/lab.md).

!!! failure "DNS works locally on the DC but not from other machines"
    Windows Defender Firewall on the domain controller is blocking UDP port 53.
    Add explicit inbound rules for UDP and TCP 53 rather than disabling the
    firewall permanently.

!!! failure "Name resolves from Windows but not from Linux"
    `systemd-resolved` has cached a negative answer.
    Run `sudo systemctl restart systemd-resolved`.

---

## Active Directory and domain join

!!! failure "Domain join fails with a DNS error"
    The client's DNS server must be the domain controller (192.168.5.2), never the
    home router or a public resolver. Domain location depends on SRV records that
    only the AD DNS server holds.

!!! failure "Domain join fails citing a duplicate name or SID"
    The VM was cloned without generalisation. Run
    `sysprep.exe /generalize /oobe /reboot` and retry. See [Lab 6](modules/m06/lab.md).

!!! failure "Windows 11 Home cannot join the domain or accept RDP"
    Both are Pro-only features. Upgrade in place with `changepk.exe` using a generic
    Pro key; applications and data are preserved. See [Lab 5](modules/m05/lab.md).

---

## Time and Kerberos

!!! failure "'Couldn't join realm: Not enough permissions'"
    Usually clock skew rather than rights. Kerberos rejects a skew greater than five
    minutes. Compare `date` on both machines before assuming a permissions problem.

!!! failure "'The computer did not resync because no time data was available'"
    Expected on an isolated network \u2014 the external NTP peer is unreachable. Set the
    domain controller's clock manually and mark it reliable with
    `w32tm /config /syncfromflags:NO /reliable:yes /update`.

!!! failure "Clocks drift apart after the host sleeps"
    A suspended host freezes guest clocks. Disable host sleep and hibernation, and
    untick **Synchronize guest time with host** in VM Settings \u2192 Options \u2192
    VMware Tools.

---

## Linux

!!! failure "Static IP disappears after reboot"
    `ip addr add` applies only to the running kernel state. Define the address in
    `/etc/netplan/` and run `sudo netplan apply`. If the file is regenerated on
    boot, run `sudo touch /etc/cloud/cloud-init.disabled`.

!!! failure "netplan apply reports a YAML parse error"
    YAML rejects tab characters. Replace tabs with spaces and keep indentation
    consistent. Use `sudo netplan try` to test changes safely \u2014 it reverts
    automatically if connectivity is lost.

!!! failure "systemctl status ssh shows inactive (dead)"
    Ubuntu 24.04 uses socket activation, so SSH starts on demand. Confirm with
    `ss -tlnp | grep :22`. To remove the ambiguity, run
    `sudo systemctl enable --now ssh`.

!!! failure "apt install fails on the isolated network"
    There is no route to the Ubuntu repositories from VMnet1. Temporarily attach a
    bridged or NAT adapter, install the packages, snapshot the VM, then switch back
    to VMnet1. This staged build is the documented procedure for the Linux node.

!!! failure "realm join succeeds but id returns nothing"
    Clear the SSSD cache:
    ```bash
    sudo systemctl stop sssd
    sudo rm -f /var/lib/sss/db/*
    sudo systemctl start sssd
    ```

!!! failure "Every domain user can log into the Linux node"
    This is the default after joining. Restrict access explicitly:
    ```bash
    sudo realm deny --all
    sudo realm permit -g LinuxAdmins@majorproject.local
    ```

---

## Host and hypervisor

!!! failure "Host fans run constantly with no VM powered on"
    The VMware kernel drivers are loading at startup. Set `vmx86`, `vmci`, and
    `hcmon` to demand start:
    ```
    sc config vmx86 start= demand
    ```

!!! failure "VMs terminate unexpectedly (Kernel-Power Event ID 41)"
    The guest was killed rather than shut down, typically because the host slept or
    ran out of memory. Disable host sleep and hibernation, keep the laptop on mains
    power, and reduce the number of concurrently running VMs.
