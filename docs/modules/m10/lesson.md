# Lesson 10 — Cross-Platform DNS

!!! abstract "Why this matters"
    Addressing machines by IP does not scale and does not survive change. Names are the interface humans and services actually use.

## The core concept

A Linux host that is not domain-joined does not register itself in AD DNS, so an **A record** must be created manually. Once present, and with the client's search domain configured, the host is reachable by name from anywhere in the domain. On the Linux side, `systemd-resolved` caches results and may need restarting after DNS changes.

### An analogy

Adding the A record is listing a new business in the phone book. The shop existed before, but nobody could look it up by name.

## Worked example

With the record in place and `search majorproject.local` configured, `ssh youruser@linux-server` resolves to `linux-server.majorproject.local` and then to 192.168.5.130 — no IP address typed anywhere.

!!! example "From this project"
    A common asymmetry is that a name resolves from Windows but not from Linux. This is almost always `systemd-resolved` caching a previous negative answer; restarting it clears the condition.

## Common misconceptions

!!! failure "“Any host on the network registers itself in DNS”"
    Only domain-joined machines with dynamic updates do so. Others need manual records.

!!! failure "“A and PTR records are the same entry”"
    They are separate records in separate zones and can easily fall out of step.

!!! failure "“If Windows resolves it, Linux will too”"
    Each resolver has its own configuration and cache.

## Check your understanding

??? question "1. Why must the Linux node's A record be created manually?"
    Because it is not yet domain-joined, so it cannot perform dynamic DNS registration.

??? question "2. Which command shows the DNS servers and search domain in use on Ubuntu?"
    `resolvectl status`.

??? question "3. How do you clear a stale negative DNS answer on Ubuntu?"
    `sudo systemctl restart systemd-resolved`.

??? question "4. What does the search domain allow you to omit?"
    The domain suffix — short names are completed automatically.

??? question "5. Why is name-based access preferable to IP-based access?"
    Addresses change; names provide a stable indirection layer that survives readdressing.

---

**Next:** [Lab 10 — Registering Linux in AD DNS](lab.md)
