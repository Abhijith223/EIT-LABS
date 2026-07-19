# Lesson 8 — Linux Basics

!!! abstract "Why this matters"
    Real enterprises are mixed estates. Being fluent only in Windows administration limits you severely.

## The core concept

**LVM (Logical Volume Management)** inserts an abstraction layer between physical disks and mounted filesystems, so volumes can be resized or extended without repartitioning. **OpenSSH** provides encrypted remote shell access and is the standard administrative channel for Linux servers.

### An analogy

Traditional partitions are rooms with load-bearing walls: changing the layout means demolition. LVM is a warehouse with movable partitions — you can resize a space without rebuilding the structure.

## Worked example

The guided LVM layout on a 40 GB virtual disk produces a volume group with a root logical volume. Confirming with `lsblk` shows `ubuntu--vg-ubuntu--lv` nested under the physical disk, which is how you know LVM is genuinely in use rather than a plain partition.

!!! example "From this project"
    Ubuntu 24.04 uses socket activation for SSH, so `systemctl status ssh` may report `inactive (dead)` while the service is nonetheless available on demand. Checking `ss -tlnp | grep :22` is the more reliable test.

## Common misconceptions

!!! failure "“LVM is only useful on large servers”"
    Even in a lab it allows a volume to be extended without reinstalling.

!!! failure "“'inactive (dead)' means SSH is broken”"
    Under socket activation the service starts when a connection arrives; check the listening port instead.

!!! failure "“Ubuntu Server includes a desktop”"
    It is command-line only by design, which is exactly how servers are administered in practice.

## Check your understanding

??? question "1. What advantage does LVM provide over fixed partitions?"
    Logical volumes can be resized, extended across disks, and snapshotted without repartitioning.

??? question "2. Which command shows the block device and LVM layout?"
    `lsblk`.

??? question "3. Why might `systemctl status ssh` show inactive on Ubuntu 24.04?"
    SSH is socket-activated; it starts on demand when a connection arrives.

??? question "4. Which command confirms a service is genuinely listening on port 22?"
    `ss -tlnp | grep :22`.

??? question "5. Why install OpenSSH during installation rather than afterwards?"
    Because on an isolated network you may have no way to download packages later.

---

**Next:** [Lab 8 — Ubuntu Server Installation](lab.md)
