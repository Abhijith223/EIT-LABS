# Lab 7 — NTP and Time Synchronisation

## Objective

Establish the domain controller as the authoritative time source and synchronise all members within the Kerberos tolerance.

## Prerequisites

- Modules 1–6 complete

## Estimated time

30 minutes

## Steps

### 1. Set the correct time zone on every machine.

```
tzutil /s "Singapore Standard Time"
```

!!! success "Expected result"
    No output means success.

### 2. Make the domain controller authoritative (required on an isolated network).

```
w32tm /config /syncfromflags:NO /reliable:yes /update
```

!!! success "Expected result"
    The command completed successfully.

### 3. Point domain members at the domain hierarchy.

```
w32tm /config /syncfromflags:domhier /update
```

!!! success "Expected result"
    The command completed successfully.

### 4. Force a resync and confirm the source.

```
w32tm /resync /force & w32tm /query /status
```

!!! success "Expected result"
    Source: <your-DC>.majorproject.local, with time within 5 minutes of the DC.

## Verification

```
w32tm /query /status
```

??? success "Expected output"
    Source shows the domain hierarchy and clocks are within the five-minute Kerberos window.

## Troubleshooting

!!! failure "'The computer did not resync because no time data was available'"
    Expected on an isolated network. Set the DC clock manually and mark it reliable rather than pointing at an external peer.

!!! failure "Clocks drift again after the host sleeps"
    Disable host sleep and untick VMware Tools time synchronisation in VM Settings.

---

**Next:** [Lesson 8](../m08/lesson.md)
