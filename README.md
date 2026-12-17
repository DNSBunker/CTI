# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-541%2C726-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-17%2C656-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--17_02%3A23_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-17 02:23 UTC</sub>

| | |
|---|---:|
| Active domains | **541,726** |
| Added in the last 24 hours | 17,656 |
| Added in the last 7 days | 169,711 |
| Added in the last 30 days | 3,212,099 |
| Retired in the last 30 days (offline or cleaned up) | 374,020 |
| Top-level domains represented | 715 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 23.2 % |
| Domains containing hyphens | 20.1 % |
| Average domain length | 18.9 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 18 – Dec 17 (UTC)"
    x-axis ["18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17"]
    y-axis "domains" 0 --> 1200000
    bar [418, 20356, 721638, 302590, 102224, 1065553, 232121, 90433, 33730, 114377, 34920, 24901, 10065, 20330, 55014, 32053, 32625, 25656, 26277, 19955, 24612, 39468, 13072, 42640, 19078, 32968, 33590, 21859, 16948, 2628]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Nov 18 – Dec 17 (UTC)"
    x-axis ["18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17"]
    y-axis "domains"
    line [379894, 376537, 1059296, 1334519, 1422467, 1477941, 537165, 617721, 638075, 733171, 726959, 682704, 684961, 696269, 736187, 757052, 690568, 704463, 715004, 721307, 728971, 754903, 761928, 796147, 809466, 825126, 598195, 486516, 543434, 541726]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-17 | 2,628 | 3,937 |
| 2026-12-16 | 16,948 | 84,568 |
| 2026-12-15 | 21,859 | 5,963 |
| 2026-12-14 | 33,590 | 25,700 |
| 2026-12-13 | 32,968 | 14,413 |
| 2026-12-12 | 19,078 | 4,745 |
| 2026-12-11 | 42,640 | 5,399 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 184,843 | 34.1 % | ████████████████████ |
| 2 | `.click` | 25,975 | 4.8 % | ███ |
| 3 | `.shop` | 25,119 | 4.6 % | ███ |
| 4 | `.digital` | 21,464 | 4.0 % | ██ |
| 5 | `.net` | 20,520 | 3.8 % | ██ |
| 6 | `.xyz` | 19,190 | 3.5 % | ██ |
| 7 | `.org` | 13,426 | 2.5 % | █ |
| 8 | `.top` | 12,231 | 2.3 % | █ |
| 9 | `.info` | 10,595 | 2.0 % | █ |
| 10 | `.cc` | 10,205 | 1.9 % | █ |
| 11 | `.sbs` | 8,695 | 1.6 % | █ |
| 12 | `.app` | 8,572 | 1.6 % | █ |
| 13 | `.cn` | 8,157 | 1.5 % | █ |
| 14 | `.live` | 7,457 | 1.4 % | █ |
| 15 | `.dev` | 7,249 | 1.3 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 184843
    ".click" : 25975
    ".shop" : 25119
    ".digital" : 21464
    ".net" : 20520
    "other" : 263805
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| WhatsApp | 3,829 | ████████████████████ |
| Google | 3,466 | ██████████████████ |
| Coinbase | 2,215 | ████████████ |
| Apple / iCloud | 2,091 | ███████████ |
| Meta / Facebook | 1,622 | ████████ |
| PayPal | 1,614 | ████████ |
| MetaMask | 1,198 | ██████ |
| Microsoft / Office 365 | 1,169 | ██████ |
| Amazon | 1,161 | ██████ |
| Instagram | 762 | ████ |
| Netflix | 690 | ████ |
| LinkedIn | 472 | ██ |
| Telegram | 465 | ██ |
| Trust Wallet | 446 | ██ |
| TikTok | 300 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `casino` | 4,353 | ████████████████████ |
| `login` | 3,052 | ██████████████ |
| `service` | 3,028 | ██████████████ |
| `trade` | 2,885 | █████████████ |
| `invest` | 2,241 | ██████████ |
| `bet` | 1,682 | ████████ |
| `wallet` | 1,438 | ███████ |
| `update` | 1,429 | ███████ |
| `support` | 1,300 | ██████ |
| `secure` | 1,251 | ██████ |
| `account` | 1,152 | █████ |
| `connect` | 889 | ████ |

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
