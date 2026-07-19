# Lab 1 — VMware Workstation Setup

## Objective

Install VMware Workstation Pro, establish a consistent folder structure, and configure the hypervisor services so the host does not overheat.

## Prerequisites

- A 64-bit Windows host with virtualization enabled in BIOS/UEFI
- At least 16 GB RAM and an SSD
- Local administrator rights

## Estimated time

30 minutes

## Steps

### 1. Install VMware Workstation Pro and create the folder structure.

```
mkdir C:\VMware\VMs & mkdir C:\VMware\ISOs
```

!!! success "Expected result"
    Both directories created with no error.

### 2. Set the VMware kernel drivers to Demand start so they do not run at boot.

```
sc config vmx86 start= demand
```

!!! success "Expected result"
    [SC] ChangeServiceConfig SUCCESS

### 3. Confirm the driver is not running while no VM is powered on.

```
sc query vmx86
```

!!! success "Expected result"
    STATE : 1  STOPPED

## Verification

```
sc query vmx86
```

??? success "Expected output"
    STATE : 1 STOPPED — the driver starts only when a VM runs.

## Troubleshooting

!!! failure "VMware reports that VT-x is disabled"
    Reboot into BIOS/UEFI and enable Intel VT-x or AMD-V. On some laptops this setting is hidden until Secure Boot is toggled.

!!! failure "Host fans run constantly with no VM powered on"
    The kernel drivers are set to Automatic. Apply step 2 to `vmx86`, `vmci`, and `hcmon`.

---

**Next:** [Lesson 2](../m02/lesson.md)
