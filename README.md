# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-643%2C618-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-0-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--29_01%3A23_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-29 01:23 UTC</sub>

| | |
|---|---:|
| Active domains | **643,618** |
| Added in the last 24 hours | 0 |
| Added in the last 7 days | 0 |
| Added in the last 30 days | 602,716 |
| Retired in the last 30 days (offline or cleaned up) | 326,009 |
| Top-level domains represented | 720 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 28.3 % |
| Domains containing hyphens | 28.7 % |
| Average domain length | 21.1 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 30 – Dec 29 (UTC)"
    x-axis ["30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 52164, 72648, 8074, 0, 0, 0, 0, 0, 0, 0, 0]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 29 (UTC)"
    x-axis ["17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29"]
    y-axis "domains"
    line [589978, 819754, 750821, 763147, 585343, 585343, 580599, 628019, 631186, 634637, 639137, 643340, 643618]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-29 | 0 | 145 |
| 2026-12-28 | 0 | 4,174 |
| 2026-12-27 | 0 | 3,662 |
| 2026-12-26 | 0 | 4,640 |
| 2026-12-25 | 0 | 6,832 |
| 2026-12-24 | 0 | 10,999 |
| 2026-12-23 | 0 | 4,568 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 204,056 | 31.7 % | ████████████████████ |
| 2 | `.dev` | 46,567 | 7.2 % | █████ |
| 3 | `.app` | 32,658 | 5.1 % | ███ |
| 4 | `.org` | 31,077 | 4.8 % | ███ |
| 5 | `.io` | 28,286 | 4.4 % | ███ |
| 6 | `.click` | 23,430 | 3.6 % | ██ |
| 7 | `.shop` | 23,114 | 3.6 % | ██ |
| 8 | `.digital` | 19,938 | 3.1 % | ██ |
| 9 | `.net` | 17,726 | 2.8 % | ██ |
| 10 | `.xyz` | 17,216 | 2.7 % | ██ |
| 11 | `.top` | 10,767 | 1.7 % | █ |
| 12 | `.info` | 9,460 | 1.5 % | █ |
| 13 | `.website` | 8,754 | 1.4 % | █ |
| 14 | `.cn` | 7,828 | 1.2 % | █ |
| 15 | `.me` | 7,631 | 1.2 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 204056
    ".dev" : 46567
    ".app" : 32658
    ".org" : 31077
    ".io" : 28286
    "other" : 300974
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| Coinbase | 5,651 | ████████████████████ |
| MetaMask | 4,053 | ██████████████ |
| Google | 3,393 | ████████████ |
| WhatsApp | 3,348 | ████████████ |
| Amazon | 2,428 | █████████ |
| Meta / Facebook | 2,330 | ████████ |
| Apple / iCloud | 2,077 | ███████ |
| PayPal | 1,881 | ███████ |
| Microsoft / Office 365 | 1,824 | ██████ |
| Instagram | 1,406 | █████ |
| Netflix | 1,300 | █████ |
| Ledger | 1,019 | ████ |
| OpenSea | 959 | ███ |
| Trust Wallet | 594 | ██ |
| LinkedIn | 537 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 6,918 | ████████████████████ |
| `wallet` | 5,138 | ███████████████ |
| `service` | 4,050 | ████████████ |
| `casino` | 3,199 | █████████ |
| `support` | 3,160 | █████████ |
| `trade` | 2,886 | ████████ |
| `auth` | 2,715 | ████████ |
| `help` | 2,713 | ████████ |
| `account` | 2,575 | ███████ |
| `secure` | 2,322 | ███████ |
| `invest` | 2,030 | ██████ |
| `update` | 1,883 | █████ |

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

- Automated checks evaluate candidate domains and periodically reassess listed entries. Removal can take several checks.
- An allowlist protects known services. A separate list of shared hosting domains helps limit blocks to individual tenants.
- RPZ and Adblock rules cover the listed domain and its subdomains. For the plain text list, matching depends on your client.

## False positives

If a legitimate service is blocked, [open an issue](https://github.com/DNSBunker/CTI/issues/new?title=False%20positive%3A%20) with the affected hostname, list format and a brief description of the service. Omit private URLs, account details and query logs.

## License

This edition of the blocklist is available under the [GNU General Public License](LICENSE.md), version 3 or (at your option) any later version. Earlier releases retain their original terms.

SPDX-License-Identifier: GPL-3.0-or-later

---

Project: [dnsbunker.org](https://dnsbunker.org) · Repository: [github.com/DNSBunker/CTI](https://github.com/DNSBunker/CTI)
