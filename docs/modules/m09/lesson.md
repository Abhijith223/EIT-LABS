# Lesson 9 — SSH

!!! abstract "Why this matters"
    A server whose address changes is a server nobody can find. Persistent addressing is the difference between a lab and a demo.

## The core concept

Ubuntu configures networking through **netplan**, a YAML front-end that renders configuration for systemd-networkd. Addresses set with `ip addr add` exist only in memory and vanish at reboot; netplan makes them persistent. YAML is indentation-sensitive and rejects tab characters entirely.

### An analogy

`ip addr add` is writing an address on your hand. Netplan is updating the official register. One survives a shower; the other survives a reboot.

## Worked example

A complete netplan stanza specifies the address with its prefix, a default route, the nameserver (the domain controller), and the search domain — the last of which lets short hostnames resolve without typing the full FQDN.

!!! example "From this project"
    When DHCP was disabled on VMnet1 in this project, the Linux node lost its address entirely. A temporary `ip addr add` restored connectivity, but only defining it in netplan made it survive a reboot.

## Common misconceptions

!!! failure "“`ip addr add` is a permanent fix”"
    It lasts until reboot, or until the interface is brought down.

!!! failure "“YAML accepts tabs”"
    It does not. Tabs cause a parse failure; use spaces.

!!! failure "“The interface is always eth0”"
    Modern Linux uses predictable names such as `ens33`. Always confirm with `ip addr`.

## Check your understanding

??? question "1. Why does an address set with `ip addr add` disappear after reboot?"
    It is applied only to the running kernel state and is not written to any configuration file.

??? question "2. Which command applies a netplan configuration?"
    `sudo netplan apply`.

??? question "3. What does the `search` directive achieve?"
    It appends the domain automatically so short hostnames resolve to their fully qualified names.

??? question "4. Why must the nameserver be the domain controller?"
    Because only the AD DNS server holds the records and SRV entries for the domain.

??? question "5. Which command safely tests a risky netplan change?"
    `sudo netplan try`, which automatically reverts if connectivity is lost.

---

**Next:** [Lab 9 — Static IP and SSH from the Jumphost](lab.md)
