# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-704%2C374-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-25%2C304-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--05_23%3A44_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-CC0--1.0-6c757d?style=flat-square)

A continuously maintained blocklist of **active malicious domains**: phishing, malware delivery, scams, fraudulent shops and investment schemes, and the infrastructure behind them. Every entry is verified before it is published, and removed again once it is offline or no longer malicious, so the list stays current instead of growing forever.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-05 23:44 UTC</sub>

| | |
|---|---:|
| Active domains | **704,374** |
| Added in the last 24 hours | 25,304 |
| Added in the last 7 days | 200,292 |
| Added in the last 30 days | 3,643,526 |
| Retired in the last 30 days (offline or cleaned up) | 272,140 |
| Top-level domains represented | 701 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 28.4 % |
| Domains containing hyphens | 29.9 % |
| Average domain length | 20.8 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 6 – Dec 5 (UTC)"
    x-axis ["6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5"]
    y-axis "domains" 0 --> 1200000
    bar [292213, 87546, 58360, 41156, 47623, 52549, 48149, 19581, 19803, 20986, 19995, 16913, 418, 20356, 721638, 302590, 102224, 1065553, 232121, 90433, 33730, 114377, 34920, 24901, 10065, 20330, 55014, 32053, 32625, 25304]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Nov 6 – Dec 5 (UTC)"
    x-axis ["6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5"]
    y-axis "domains"
    line [272088, 346388, 396638, 382009, 418143, 355765, 344361, 334208, 339933, 354999, 368552, 379552, 379894, 376537, 1059296, 1334519, 1422467, 1477941, 537165, 617721, 638075, 733171, 726959, 682704, 684961, 696269, 736187, 757052, 690568, 704374]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-05 | 25,304 | 7,360 |
| 2026-12-04 | 32,625 | 9,870 |
| 2026-12-03 | 32,053 | 8,355 |
| 2026-12-02 | 55,014 | 12,157 |
| 2026-12-01 | 20,330 | 7,001 |
| 2026-11-30 | 10,065 | 7,083 |
| 2026-11-29 | 24,901 | 6,191 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 229,567 | 32.6 % | ████████████████████ |
| 2 | `.app` | 48,447 | 6.9 % | ████ |
| 3 | `.io` | 37,584 | 5.3 % | ███ |
| 4 | `.org` | 33,143 | 4.7 % | ███ |
| 5 | `.click` | 26,312 | 3.7 % | ██ |
| 6 | `.shop` | 24,833 | 3.5 % | ██ |
| 7 | `.digital` | 20,312 | 2.9 % | ██ |
| 8 | `.net` | 19,970 | 2.8 % | ██ |
| 9 | `.dev` | 19,157 | 2.7 % | ██ |
| 10 | `.xyz` | 18,154 | 2.6 % | ██ |
| 11 | `.top` | 13,724 | 1.9 % | █ |
| 12 | `.cc` | 11,484 | 1.6 % | █ |
| 13 | `.info` | 11,310 | 1.6 % | █ |
| 14 | `.sbs` | 10,207 | 1.4 % | █ |
| 15 | `.cn` | 9,177 | 1.3 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 229567
    ".app" : 48447
    ".io" : 37584
    ".org" : 33143
    ".click" : 26312
    "other" : 329321
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| MetaMask | 7,335 | ████████████████████ |
| Coinbase | 6,154 | █████████████████ |
| WhatsApp | 5,707 | ████████████████ |
| Google | 3,363 | █████████ |
| Meta / Facebook | 2,535 | ███████ |
| Apple / iCloud | 2,460 | ███████ |
| Microsoft / Office 365 | 1,970 | █████ |
| Amazon | 1,898 | █████ |
| Netflix | 1,705 | █████ |
| PayPal | 1,606 | ████ |
| OpenSea | 1,587 | ████ |
| Instagram | 1,494 | ████ |
| Ledger | 676 | ██ |
| Telegram | 638 | ██ |
| Trust Wallet | 635 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 8,865 | ████████████████████ |
| `wallet` | 6,642 | ███████████████ |
| `casino` | 6,078 | ██████████████ |
| `help` | 5,123 | ████████████ |
| `service` | 4,332 | ██████████ |
| `support` | 3,701 | ████████ |
| `trade` | 3,192 | ███████ |
| `secure` | 3,028 | ███████ |
| `account` | 2,952 | ███████ |
| `invest` | 2,410 | █████ |
| `connect` | 2,289 | █████ |
| `update` | 2,274 | █████ |

## Files

| File | Format | Use it with |
|---|---|---|
| [`domains.txt`](https://raw.githubusercontent.com/DNSBunker/CTI/main/domains.txt) | one domain per line | Technitium, Blocky, dnsmasq/Unbound scripts, firewalls, SIEM enrichment |
| [`adblock.txt`](https://raw.githubusercontent.com/DNSBunker/CTI/main/adblock.txt) | `\|\|domain^` | AdGuard Home, Pi-hole v6, uBlock Origin, AdGuard, NextDNS-style filters |
| [`rpz.txt`](https://raw.githubusercontent.com/DNSBunker/CTI/main/rpz.txt) | DNS Response Policy Zone | BIND, Unbound, Knot Resolver, PowerDNS Recursor |

Each entry covers the domain **and all of its subdomains**. On shared hosting and cloud platforms only the individual malicious hostname is listed, never the platform itself.

<details><summary><b>AdGuard Home / Pi-hole</b></summary>

AdGuard Home: *Filters → DNS blocklists → Add blocklist → Add a custom list* and enter

```
https://raw.githubusercontent.com/DNSBunker/CTI/main/adblock.txt
```

Pi-hole v6: *Lists → Add a new subscribed list* with the same URL (the adblock format also blocks subdomains).

</details>

<details><summary><b>uBlock Origin / AdGuard browser extension</b></summary>

[Subscribe with one click](https://subscribe.adblockplus.org/?location=https%3A%2F%2Fraw.githubusercontent.com%2FDNSBunker%2FCTI%2Fmain%2Fadblock.txt&title=xRuffKez%20CTI%20%28Cyber%20Threat%20Intelligence%29), or add the URL under *Filter lists → Import*:

```
https://raw.githubusercontent.com/DNSBunker/CTI/main/adblock.txt
```

</details>

<details><summary><b>Unbound (RPZ)</b></summary>

```yaml
rpz:
    name: cti.rpz
    url: https://raw.githubusercontent.com/DNSBunker/CTI/main/rpz.txt
    rpz-action-override: nxdomain
    rpz-log: yes
    rpz-log-name: cti
```

</details>

<details><summary><b>BIND 9 (RPZ)</b></summary>

Fetch the zone periodically, e.g. hourly from cron:

```sh
curl -fsS -o /var/named/cti.rpz.tmp https://raw.githubusercontent.com/DNSBunker/CTI/main/rpz.txt && mv /var/named/cti.rpz.tmp /var/named/cti.rpz && rndc reload cti.rpz
```

```
zone "cti.rpz" { type primary; file "/var/named/cti.rpz"; };
options { response-policy { zone "cti.rpz"; }; };
```

</details>

<details><summary><b>Knot Resolver / PowerDNS Recursor</b></summary>

Knot Resolver 5:

```lua
policy.add(policy.rpz(policy.DENY, '/etc/knot-resolver/cti.rpz', true))
```

PowerDNS Recursor (Lua config):

```lua
rpzFile("/etc/powerdns/cti.rpz", {defpol=Policy.NXDOMAIN})
```

Download the zone file as shown for BIND.

</details>

## Listing policy

- **Verified before listing.** A domain is published only after it has been confirmed as active and malicious; suspicious-looking names alone are not enough.
- **Continuously re-verified.** Entries that go offline or are no longer malicious are removed automatically. The list reflects current threats, not history.
- **Precise.** Shared platforms (hosting, cloud, CDN, dynamic DNS) are never listed as a whole; only the individual hostname is.
- **Protected services.** Well-known legitimate services are on an allowlist and are never listed.

## False positives

Found a legitimate domain on the list? Please [open an issue](https://github.com/DNSBunker/CTI/issues/new?title=False%20positive%3A%20) with the domain and a short note why it is legitimate. Reports are reviewed with priority, and a confirmed false positive is removed from every file with the next update.

## Privacy

This project does not collect, store or publish any user data, queries or network metadata.

>[!NOTE]
>DNSBunker.org Resolvers User Data and Queries are NOT used by this CTI project by any means!

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/): to the extent possible under law, DNSBunker.org / xRuffKez has waived all copyright and related rights to these lists. Use, copy, modify and redistribute them freely, also commercially, without asking.  
SPDX-License-Identifier: CC0-1.0

---

Project: [dnsbunker.org](https://dnsbunker.org) · Repository: [github.com/DNSBunker/CTI](https://github.com/DNSBunker/CTI)
