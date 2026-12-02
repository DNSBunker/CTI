# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-704%2C145-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-27%2C146-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--02_11%3A48_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-CC0--1.0-6c757d?style=flat-square)

A continuously maintained blocklist of **active malicious domains**: phishing, malware delivery, scams, fraudulent shops and investment schemes, and the infrastructure behind them. Every entry is verified before it is published, and removed again once it is offline or no longer malicious, so the list stays current instead of growing forever.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-02 11:48 UTC</sub>

| | |
|---|---:|
| Active domains | **704,145** |
| Added in the last 24 hours | 27,146 |
| Added in the last 7 days | 252,916 |
| Added in the last 30 days | 3,513,123 |
| Retired in the last 30 days (offline or cleaned up) | 240,672 |
| Top-level domains represented | 691 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 29.2 % |
| Domains containing hyphens | 35.4 % |
| Average domain length | 21.9 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 3 – Dec 2 (UTC)"
    x-axis ["3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2"]
    y-axis "domains" 0 --> 1200000
    bar [0, 0, 0, 292213, 87546, 58360, 41156, 47623, 52549, 48149, 19581, 19803, 20986, 19995, 16913, 418, 20356, 721638, 302590, 102224, 1065553, 232121, 90433, 33730, 114377, 34920, 24901, 10065, 20330, 14593]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Nov 6 – Dec 2 (UTC)"
    x-axis ["6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2"]
    y-axis "domains"
    line [272088, 346388, 396638, 382009, 418143, 355765, 344361, 334208, 339933, 354999, 368552, 379552, 379894, 376537, 1059296, 1334519, 1422467, 1477941, 537165, 617721, 638075, 733171, 726959, 682704, 684961, 696269, 704145]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-02 | 14,593 | 6,274 |
| 2026-12-01 | 20,330 | 7,001 |
| 2026-11-30 | 10,065 | 7,083 |
| 2026-11-29 | 24,901 | 6,191 |
| 2026-11-28 | 34,920 | 38,583 |
| 2026-11-27 | 114,377 | 11,884 |
| 2026-11-26 | 33,730 | 10,026 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 201,137 | 28.6 % | ████████████████████ |
| 2 | `.dev` | 71,400 | 10.1 % | ███████ |
| 3 | `.io` | 52,009 | 7.4 % | █████ |
| 4 | `.app` | 46,288 | 6.6 % | █████ |
| 5 | `.org` | 28,655 | 4.1 % | ███ |
| 6 | `.click` | 25,531 | 3.6 % | ███ |
| 7 | `.shop` | 20,886 | 3.0 % | ██ |
| 8 | `.digital` | 19,843 | 2.8 % | ██ |
| 9 | `.xyz` | 17,480 | 2.5 % | ██ |
| 10 | `.net` | 16,943 | 2.4 % | ██ |
| 11 | `.top` | 13,856 | 2.0 % | █ |
| 12 | `.info` | 10,560 | 1.5 % | █ |
| 13 | `.cc` | 10,202 | 1.4 % | █ |
| 14 | `.sbs` | 10,108 | 1.4 % | █ |
| 15 | `.cn` | 8,843 | 1.3 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 201137
    ".dev" : 71400
    ".io" : 52009
    ".app" : 46288
    ".org" : 28655
    "other" : 304656
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| Coinbase | 12,956 | ████████████████████ |
| MetaMask | 10,792 | █████████████████ |
| WhatsApp | 5,996 | █████████ |
| Google | 3,348 | █████ |
| Apple / iCloud | 2,656 | ████ |
| Meta / Facebook | 2,618 | ████ |
| Microsoft / Office 365 | 2,028 | ███ |
| Amazon | 1,987 | ███ |
| OpenSea | 1,881 | ███ |
| Netflix | 1,734 | ███ |
| PayPal | 1,722 | ███ |
| Instagram | 1,516 | ██ |
| Ledger | 1,498 | ██ |
| Trust Wallet | 821 | █ |
| Telegram | 665 | █ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 13,495 | ████████████████████ |
| `wallet` | 11,022 | ████████████████ |
| `help` | 6,783 | ██████████ |
| `auth` | 5,206 | ████████ |
| `support` | 5,029 | ███████ |
| `casino` | 4,454 | ███████ |
| `service` | 4,212 | ██████ |
| `secure` | 4,018 | ██████ |
| `account` | 3,238 | █████ |
| `trade` | 3,159 | █████ |
| `connect` | 2,724 | ████ |
| `claim` | 2,516 | ████ |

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
