# Lesson 1 — Virtualization

!!! abstract "Why this matters"
    Every machine in this course is a virtual machine. If the hypervisor is misconfigured, nothing else works — and on a laptop, a badly configured hypervisor will cook your CPU.

## The core concept

A **hypervisor** creates virtual hardware that a guest operating system believes is real. VMware Workstation is a *type-2* hypervisor: it runs as an application on top of Windows rather than directly on the metal. It presents each guest with a virtual CPU, RAM, disk, and network adapter, and multiplexes those onto the physical hardware underneath.

### An analogy

Think of your laptop as an apartment building. The hypervisor is the building manager: it divides the total floor space into separate flats, gives each tenant their own front door, and makes sure nobody can walk into a neighbour's living room — even though everyone shares the same foundations and plumbing.

## Worked example

A host with 16 GB of RAM running four VMs at 4 GB each has committed 16 GB before Windows itself has taken a byte. VMware handles this with memory overcommit and paging, but performance collapses once it starts swapping. In practice this is why the lab allocates carefully rather than maximally.

!!! example "From this project"
    During this project the host laptop began running hot with its fans at full speed even when no VM was powered on. The cause was VMware's kernel drivers (`vmx86`, `vmci`, `hcmon`) loading at Windows startup and staying resident. Switching those services to demand start resolved it, and is now step 2 of the lab.

## Common misconceptions

!!! failure "“More RAM allocated to a VM is always better”"
    Over-allocating starves the host and forces swapping, which is far slower than simply giving the guest less memory.

!!! failure "“A type-2 hypervisor is just an emulator”"
    VMware uses hardware virtualization extensions (Intel VT-x / AMD-V), so guest instructions execute natively on the physical CPU.

!!! failure "“Snapshots are backups”"
    A snapshot is a point-in-time delta chained to the parent disk. If the base disk is lost or corrupted, the snapshot is worthless.

## Check your understanding

??? question "1. What distinguishes a type-1 from a type-2 hypervisor?"
    A type-1 runs directly on hardware (ESXi, Hyper-V); a type-2 runs as an application on a host operating system (VMware Workstation, VirtualBox).

??? question "2. Why set the VMware kernel drivers to demand start?"
    So they load only when a virtual machine actually runs, rather than consuming host resources continuously from boot.

??? question "3. Which CPU feature must be enabled in BIOS for virtualization?"
    Intel VT-x or AMD-V, ideally with Extended Page Tables or Rapid Virtualization Indexing.

??? question "4. Why is an SSD strongly recommended for a multi-VM lab?"
    Several guests issuing disk I/O simultaneously saturate a mechanical drive, making boot and snapshot operations unusably slow.

??? question "5. What does memory overcommit mean?"
    Allocating more total guest RAM than the host physically has, relying on the hypervisor to page memory in and out at a significant performance cost.

---

**Next:** [Lab 1 — VMware Workstation Setup](lab.md)
