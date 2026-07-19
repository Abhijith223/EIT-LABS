# Lesson 4 — DNS

!!! abstract "Why this matters"
    DNS is the most common root cause of “the domain is broken”. Understanding forward and reverse zones saves hours of misdiagnosis.

## The core concept

A **forward lookup zone** maps names to addresses; a **reverse lookup zone** maps addresses back to names using PTR records in the `in-addr.arpa` namespace. AD-integrated zones store their data in the directory itself and replicate with it. Clients also use a **DNS suffix search list** so a short name like `linux-server` is automatically tried as `linux-server.majorproject.local`.

### An analogy

A forward zone is a phone book: you know the name and want the number. A reverse zone is caller ID: you have the number and want the name. Most networks have a phone book; many never set up caller ID, which is why reverse lookups so often fail.

## Worked example

Running `nslookup 192.168.5.2` is *not* a test of whether DNS works — it requests a reverse lookup of that address. Without a reverse zone it correctly returns nothing. The equivalent forward query, `nslookup majorproject.local`, is the real test.

!!! example "From this project"
    This exact confusion cost significant time in this project. Forward resolution was working perfectly, but repeated `nslookup 192.168.5.2` timeouts and a `Server: UnKnown` banner suggested a broken DNS service. The service was healthy throughout; only the reverse zone was missing.

## Common misconceptions

!!! failure "“If nslookup prints 'Server: UnKnown', DNS is broken”"
    That banner only means the resolver could not reverse-resolve the DNS server's own address. Forward resolution may be perfectly functional.

!!! failure "“Reverse zones are created automatically”"
    They are not. A reverse lookup zone must be created explicitly.

!!! failure "“A and PTR records stay in sync by themselves”"
    Only if 'Create associated pointer (PTR) record' is selected, or dynamic updates handle it.

## Check your understanding

??? question "1. What is the zone name for the 192.168.5.0/24 reverse zone?"
    `5.168.192.in-addr.arpa` — the network octets reversed.

??? question "2. Why does `nslookup 192.168.5.2` fail without a reverse zone?"
    It is a reverse query for a PTR record that does not exist; with no reverse zone there is nothing to answer with.

??? question "3. What does an AD-integrated zone gain over a standard primary zone?"
    It is stored in and replicated with Active Directory, and can require secure dynamic updates.

??? question "4. What does the DNS suffix search list do?"
    It allows short hostnames to resolve by automatically appending the configured domain suffix.

??? question "5. Which record type do clients use to locate a domain controller?"
    SRV records, such as `_ldap._tcp.majorproject.local`.

---

**Next:** [Lab 4 — DNS Configuration](lab.md)
