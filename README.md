# From a broken alert to my own DNS and mail server

**Date:** 2026-11-28

**Why `quincyx81`?** My gamer nickname plus `x81`, a nod to hex. Bonus: decimal 81 is `0x51`, which is `Q` in ASCII.

It started with a server alert reaching the wrong person. By the end of the day, I had fixed the logging problem and built authoritative DNS and mail for `quincyx81.dev` on a separate VPS.

> `203.0.113.81` is a documentation placeholder, not the real server IP. Identifying details of the other server are left out.
> Note the 81 at the end hehe >_<

## Part 1: Fixing the alert

**Symptom:** LFD (part of the CSF firewall, on a CWP server) reported that `SYSLOG may not be running correctly`.

**Findings**
- `rsyslog` showed as running, but `/var/log/messages` was empty.
- After restarting `rsyslog`, it reported an invalid journal cursor and went back to the start of the journal.
- The first test right after the restart did not appear. Later tests did, and the log file was growing.

**The cause of the original stop is not confirmed.** The restart came before recovery. Catching up on old journal entries is my best explanation for the delay.

**Alert delivery**
- Sending to Gmail bounced: the message used a sender domain whose DMARC policy it did not pass.
- As a temporary step, alerts went to a local mailbox.
- Later, they were pointed to a mailbox on my new mail server. A manual delivery test was good. **A real LFD alert is still pending.**

## Part 2: Authoritative DNS

**Stack:** Ubuntu 26.04 LTS, BIND 9, UFW

- Reinstalled an outdated VPS with a supported LTS release.
- Disabled SSH password and root login.
- Configured BIND as authoritative-only: recursion and zone transfers off.
- Registered glue records and delegated the domain to my own nameservers.
- Verified delegation with `dig +trace` and a public resolver.

## Part 3: Mail server

| Job | Tool or record |
|---|---|
| Send and receive (SMTP) | Postfix |
| Read mail (IMAP) | Dovecot 2.4 |
| TLS | Let's Encrypt via Certbot |
| Signing | OpenDKIM |
| Sender checks | SPF, DKIM, DMARC (monitoring only) |
| Reverse DNS | PTR set in the VPS provider's panel |

| Port | Use |
|---|---|
| 22/tcp | SSH |
| 53/tcp and udp | DNS |
| 25/tcp | Mail between servers |
| 80/tcp | Certificate HTTP-01 challenge |
| 465/tcp | Authenticated mail submission |
| 993/tcp | IMAP over TLS |

- Mail apps log in with a separate user that has no shell login or admin rights.
- Several aliases deliver to that one mailbox.
- SMTP login is enabled on the submission service, not on port 25.

## Repository layout

```
bind/       BIND options, zone declaration and zone file
postfix/    main.cf, master.cf and aliases
dovecot/    mail storage, TLS and Postfix login settings
opendkim/   DKIM signing config
certbot/    reload script for renewed certificates
ssh/        SSH hardening settings
```

`postfix/main.cf` is the output of `postconf -n` and `master.cf` is the output of `postconf -Mf`, not copies of the original files. These files are a reference, not a ready-to-run setup: the IP is a placeholder.

## Results

- Received mail from Gmail.
- A relay attempt from an address outside `mynetworks` got `454 Relay access denied` (run from the server against its public IP).
- Sent and received through Thunderbird using ports 465 and 993.
- A message to Gmail **passed SPF, DKIM and DMARC** and was accepted, but **landed in spam**. A new domain with little sending history may be one reason; the cause is not confirmed.

## What I learned

- A service showing "running" does not prove it is doing its job. Test the result.
- `MX` points to a hostname. `PTR` is managed by whoever controls the IP range.
- Glue records break the loop when a domain's nameservers are inside that domain.
- Delegation decides which server the public DNS asks. Creating a zone alone does not.
- Accepting mail for my own domain is different from relaying mail for strangers.
- SPF checks the sending IP, DKIM checks a signature, and DMARC ties them to the visible `From` domain.
- Passing authentication does not guarantee inbox placement.
- One swapped letter in a key path turned off TLS. `postfix check` had not caught it in my workflow, so test a real connection and read the logs.

## Not in this repository

Private keys (DKIM, TLS, SSH), passwords, mail data, raw logs and real server addresses.
