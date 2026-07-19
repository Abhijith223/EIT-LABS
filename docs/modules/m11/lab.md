# Lab 11 — Joining Linux to Active Directory with SSSD

## Objective

Join the Ubuntu node to the Active Directory domain and authenticate an SSH session using domain credentials.

## Prerequisites

- Modules 3, 4, 9 and 10 complete
- Clocks synchronised within five minutes
- Packages installed while temporarily connected to the internet

## Estimated time

60 minutes

## Steps

### 1. Confirm the clocks agree — Kerberos rejects skew beyond five minutes.

```
date
```

!!! success "Expected result"
    Within 5 minutes of the domain controller's clock.

### 2. Confirm the domain is advertised in DNS (realm discovery depends on this).

```
nslookup -type=SRV _ldap._tcp.majorproject.local
```

!!! success "Expected result"
    service = 0 100 389 <your-DC>.majorproject.local

### 3. Install the domain integration packages.

```
sudo apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin krb5-user
```

!!! success "Expected result"
    Kerberos prompts for the default realm — enter MAJORPROJECT.LOCAL in uppercase.

### 4. Set the fully qualified hostname.

```
sudo hostnamectl set-hostname linux-server.majorproject.local
```

!!! success "Expected result"
    No output; 'hostname -f' now returns the FQDN.

### 5. Discover the domain before committing to the join.

```
realm discover majorproject.local
```

!!! success "Expected result"
    type: kerberos
    server-software: active-directory
    client-software: sssd

### 6. Join the domain.

```
sudo realm join --user=Administrator majorproject.local
```

!!! success "Expected result"
    Prompts for the password, then returns silently. Silence means success.

### 7. Verify domain membership.

```
realm list
```

!!! success "Expected result"
    configured: kerberos-member

### 8. Verify a domain identity maps to a POSIX user.

```
id Administrator@majorproject.local
```

!!! success "Expected result"
    uid=13400500(administrator@majorproject.local) plus domain group memberships.

### 9. Allow short usernames and auto-create home directories.

```
sudo systemctl restart sssd && sudo pam-auth-update --enable mkhomedir
```

!!! success "Expected result"
    No errors; SSSD restarts cleanly.

### 10. Log in from the Jumphost with domain credentials.

```
ssh Administrator@linux-server
```

!!! success "Expected result"
    Authenticates with the AD password and lands in a newly created home directory.

## Verification

```
ssh Administrator@linux-server
```

??? success "Expected output"
    Login succeeds using Active Directory credentials — cross-platform identity is working.

## Troubleshooting

!!! failure "'Couldn't join realm: Not enough permissions'"
    Usually clock skew rather than rights. Compare `date` on both machines and correct the difference.

!!! failure "realm discover returns nothing"
    The SRV lookup failed. Confirm the node's DNS server is the domain controller.

!!! failure "The join succeeds but `id` fails"
    Clear the SSSD cache: stop sssd, remove `/var/lib/sss/db/*`, and start it again.

!!! failure "Every domain user can log in"
    Expected default. Run `sudo realm deny --all` then `sudo realm permit -g LinuxAdmins@majorproject.local`.

---

## You have completed the course

You now have a working enterprise lab: a domain controller with integrated DNS, a secured Jumphost, a domain-joined Windows workstation, and a Linux node authenticating against Active Directory. See the [troubleshooting index](../../troubleshooting.md) for a consolidated reference.
