# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-761%2C928-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-13%2C072-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--10_23%3A56_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-CC0--1.0-6c757d?style=flat-square)

A continuously maintained blocklist of **active malicious domains**: phishing, malware delivery, scams, fraudulent shops and investment schemes, and the infrastructure behind them. Every entry is verified before it is published, and removed again once it is offline or no longer malicious, so the list stays current instead of growing forever.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-10 23:56 UTC</sub>

| | |
|---|---:|
| Active domains | **761,928** |
| Added in the last 24 hours | 13,072 |
| Added in the last 7 days | 181,665 |
| Added in the last 30 days | 3,240,364 |
| Retired in the last 30 days (offline or cleaned up) | 279,141 |
| Top-level domains represented | 712 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 28.2 % |
| Domains containing hyphens | 29.7 % |
| Average domain length | 20.8 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 11 – Dec 10 (UTC)"
    x-axis ["11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10"]
    y-axis "domains" 0 --> 1200000
    bar [52549, 48149, 19581, 19803, 20986, 19995, 16913, 418, 20356, 721638, 302590, 102224, 1065553, 232121, 90433, 33730, 114377, 34920, 24901, 10065, 20330, 55014, 32053, 32625, 25656, 26277, 19955, 24612, 39468, 13072]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Nov 11 – Dec 10 (UTC)"
    x-axis ["11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10"]
    y-axis "domains"
    line [355765, 344361, 334208, 339933, 354999, 368552, 379552, 379894, 376537, 1059296, 1334519, 1422467, 1477941, 537165, 617721, 638075, 733171, 726959, 682704, 684961, 696269, 736187, 757052, 690568, 704463, 715004, 721307, 728971, 754903, 761928]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-10 | 13,072 | 5,504 |
| 2026-12-09 | 39,468 | 10,573 |
| 2026-12-08 | 24,612 | 14,059 |
| 2026-12-07 | 19,955 | 10,363 |
| 2026-12-06 | 26,277 | 10,446 |
| 2026-12-05 | 25,656 | 7,395 |
| 2026-12-04 | 32,625 | 9,870 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 241,211 | 31.7 % | ████████████████████ |
| 2 | `.app` | 48,349 | 6.3 % | ████ |
| 3 | `.io` | 41,831 | 5.5 % | ███ |
| 4 | `.org` | 36,319 | 4.8 % | ███ |
| 5 | `.dev` | 33,992 | 4.5 % | ███ |
| 6 | `.click` | 26,812 | 3.5 % | ██ |
| 7 | `.shop` | 25,664 | 3.4 % | ██ |
| 8 | `.net` | 22,100 | 2.9 % | ██ |
| 9 | `.digital` | 20,904 | 2.7 % | ██ |
| 10 | `.xyz` | 17,537 | 2.3 % | █ |
| 11 | `.top` | 14,441 | 1.9 % | █ |
| 12 | `.cc` | 12,244 | 1.6 % | █ |
| 13 | `.me` | 12,155 | 1.6 % | █ |
| 14 | `.info` | 11,215 | 1.5 % | █ |
| 15 | `.sbs` | 10,098 | 1.3 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 241211
    ".app" : 48349
    ".io" : 41831
    ".org" : 36319
    ".dev" : 33992
    "other" : 360226
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| MetaMask | 7,730 | ████████████████████ |
| Coinbase | 6,415 | █████████████████ |
| WhatsApp | 6,039 | ████████████████ |
| Google | 3,495 | █████████ |
| Meta / Facebook | 2,674 | ███████ |
| Apple / iCloud | 2,469 | ██████ |
| Microsoft / Office 365 | 1,972 | █████ |
| Amazon | 1,889 | █████ |
| Netflix | 1,743 | █████ |
| PayPal | 1,700 | ████ |
| OpenSea | 1,585 | ████ |
| Instagram | 1,543 | ████ |
| Ledger | 893 | ██ |
| Telegram | 671 | ██ |
| Trust Wallet | 630 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 9,728 | ████████████████████ |
| `wallet` | 7,025 | ██████████████ |
| `casino` | 6,808 | ██████████████ |
| `help` | 5,496 | ███████████ |
| `service` | 4,510 | █████████ |
| `support` | 4,422 | █████████ |
| `trade` | 3,313 | ███████ |
| `secure` | 3,195 | ███████ |
| `account` | 3,115 | ██████ |
| `invest` | 2,356 | █████ |
| `update` | 2,302 | █████ |
| `connect` | 2,216 | █████ |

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
