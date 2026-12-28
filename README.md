# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-641%2C010-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-0-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--28_09%3A05_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-28 09:05 UTC</sub>

| | |
|---|---:|
| Active domains | **641,010** |
| Added in the last 24 hours | 0 |
| Added in the last 7 days | 0 |
| Added in the last 30 days | 602,716 |
| Retired in the last 30 days (offline or cleaned up) | 323,207 |
| Top-level domains represented | 717 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 28.3 % |
| Domains containing hyphens | 28.8 % |
| Average domain length | 21.1 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 29 – Dec 28 (UTC)"
    x-axis ["29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 52164, 72648, 8074, 0, 0, 0, 0, 0, 0, 0]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 28 (UTC)"
    x-axis ["17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28"]
    y-axis "domains"
    line [589978, 819754, 750821, 763147, 585343, 585343, 580599, 628019, 631186, 634637, 639137, 641010]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-28 | 0 | 1,517 |
| 2026-12-27 | 0 | 3,662 |
| 2026-12-26 | 0 | 4,640 |
| 2026-12-25 | 0 | 6,832 |
| 2026-12-24 | 0 | 10,999 |
| 2026-12-23 | 0 | 4,568 |
| 2026-12-22 | 0 | 0 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 203,157 | 31.7 % | ████████████████████ |
| 2 | `.dev` | 46,013 | 7.2 % | █████ |
| 3 | `.app` | 32,573 | 5.1 % | ███ |
| 4 | `.org` | 31,078 | 4.8 % | ███ |
| 5 | `.io` | 28,249 | 4.4 % | ███ |
| 6 | `.click` | 23,480 | 3.7 % | ██ |
| 7 | `.shop` | 23,337 | 3.6 % | ██ |
| 8 | `.digital` | 20,055 | 3.1 % | ██ |
| 9 | `.net` | 17,659 | 2.8 % | ██ |
| 10 | `.xyz` | 16,960 | 2.6 % | ██ |
| 11 | `.top` | 10,275 | 1.6 % | █ |
| 12 | `.info` | 9,460 | 1.5 % | █ |
| 13 | `.website` | 8,429 | 1.3 % | █ |
| 14 | `.cn` | 7,825 | 1.2 % | █ |
| 15 | `.me` | 7,550 | 1.2 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 203157
    ".dev" : 46013
    ".app" : 32573
    ".org" : 31078
    ".io" : 28249
    "other" : 299940
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| Coinbase | 5,635 | ████████████████████ |
| MetaMask | 4,037 | ██████████████ |
| Google | 3,378 | ████████████ |
| WhatsApp | 3,349 | ████████████ |
| Amazon | 2,430 | █████████ |
| Meta / Facebook | 2,314 | ████████ |
| Apple / iCloud | 2,074 | ███████ |
| PayPal | 1,864 | ███████ |
| Microsoft / Office 365 | 1,817 | ██████ |
| Instagram | 1,383 | █████ |
| Netflix | 1,295 | █████ |
| Ledger | 1,021 | ████ |
| OpenSea | 955 | ███ |
| Trust Wallet | 591 | ██ |
| LinkedIn | 535 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 6,841 | ████████████████████ |
| `wallet` | 5,111 | ███████████████ |
| `service` | 4,024 | ████████████ |
| `casino` | 3,183 | █████████ |
| `support` | 3,156 | █████████ |
| `trade` | 2,893 | ████████ |
| `auth` | 2,713 | ████████ |
| `help` | 2,707 | ████████ |
| `account` | 2,571 | ████████ |
| `secure` | 2,258 | ███████ |
| `invest` | 2,048 | ██████ |
| `update` | 1,899 | ██████ |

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
