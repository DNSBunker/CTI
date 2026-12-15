# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-480%2C502-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-29%2C188-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--15_15%3A23_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-CC0--1.0-6c757d?style=flat-square)

A continuously maintained blocklist of **active malicious domains**: phishing, malware delivery, scams, fraudulent shops and investment schemes, and the infrastructure behind them. Every entry is verified before it is published, and removed again once it is offline or no longer malicious, so the list stays current instead of growing forever.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-15 15:23 UTC</sub>

| | |
|---|---:|
| Active domains | **480,502** |
| Added in the last 24 hours | 29,188 |
| Added in the last 7 days | 198,040 |
| Added in the last 30 days | 3,224,796 |
| Retired in the last 30 days (offline or cleaned up) | 293,454 |
| Top-level domains represented | 712 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 20.6 % |
| Domains containing hyphens | 19.3 % |
| Average domain length | 18.4 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 16 – Dec 15 (UTC)"
    x-axis ["16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15"]
    y-axis "domains" 0 --> 1200000
    bar [19995, 16913, 418, 20356, 721638, 302590, 102224, 1065553, 232121, 90433, 33730, 114377, 34920, 24901, 10065, 20330, 55014, 32053, 32625, 25656, 26277, 19955, 24612, 39468, 13072, 42640, 19078, 32968, 33590, 17224]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Nov 16 – Dec 15 (UTC)"
    x-axis ["16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15"]
    y-axis "domains"
    line [368552, 379552, 379894, 376537, 1059296, 1334519, 1422467, 1477941, 537165, 617721, 638075, 733171, 726959, 682704, 684961, 696269, 736187, 757052, 690568, 704463, 715004, 721307, 728971, 754903, 761928, 796147, 809466, 825126, 598195, 480502]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-15 | 17,224 | 4,668 |
| 2026-12-14 | 33,590 | 25,700 |
| 2026-12-13 | 32,968 | 14,413 |
| 2026-12-12 | 19,078 | 4,745 |
| 2026-12-11 | 42,640 | 5,399 |
| 2026-12-10 | 13,072 | 5,524 |
| 2026-12-09 | 39,468 | 10,573 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 167,473 | 34.9 % | ████████████████████ |
| 2 | `.click` | 24,925 | 5.2 % | ███ |
| 3 | `.shop` | 23,359 | 4.9 % | ███ |
| 4 | `.digital` | 21,286 | 4.4 % | ███ |
| 5 | `.net` | 19,042 | 4.0 % | ██ |
| 6 | `.xyz` | 16,091 | 3.3 % | ██ |
| 7 | `.org` | 11,434 | 2.4 % | █ |
| 8 | `.top` | 10,110 | 2.1 % | █ |
| 9 | `.info` | 9,953 | 2.1 % | █ |
| 10 | `.sbs` | 8,322 | 1.7 % | █ |
| 11 | `.app` | 8,236 | 1.7 % | █ |
| 12 | `.live` | 7,299 | 1.5 % | █ |
| 13 | `.cc` | 6,995 | 1.5 % | █ |
| 14 | `.cn` | 6,925 | 1.4 % | █ |
| 15 | `.site` | 4,939 | 1.0 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 167473
    ".click" : 24925
    ".shop" : 23359
    ".digital" : 21286
    ".net" : 19042
    "other" : 224417
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| Google | 3,391 | ████████████████████ |
| WhatsApp | 2,636 | ████████████████ |
| Coinbase | 2,196 | █████████████ |
| Apple / iCloud | 1,950 | ████████████ |
| PayPal | 1,558 | █████████ |
| Meta / Facebook | 1,542 | █████████ |
| MetaMask | 1,190 | ███████ |
| Microsoft / Office 365 | 1,118 | ███████ |
| Amazon | 1,098 | ██████ |
| Instagram | 744 | ████ |
| Netflix | 626 | ████ |
| LinkedIn | 457 | ███ |
| Trust Wallet | 444 | ███ |
| Telegram | 328 | ██ |
| Spotify | 288 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `casino` | 3,037 | ████████████████████ |
| `service` | 2,843 | ███████████████████ |
| `trade` | 2,657 | █████████████████ |
| `invest` | 2,170 | ██████████████ |
| `login` | 2,103 | ██████████████ |
| `wallet` | 1,333 | █████████ |
| `bet` | 1,281 | ████████ |
| `update` | 1,196 | ████████ |
| `support` | 1,170 | ████████ |
| `secure` | 1,140 | ████████ |
| `account` | 1,075 | ███████ |
| `connect` | 836 | ██████ |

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
