# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-628%2C056-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-0-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--24_22%3A53_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-24 22:53 UTC</sub>

| | |
|---|---:|
| Active domains | **628,056** |
| Added in the last 24 hours | 0 |
| Added in the last 7 days | 519,963 |
| Added in the last 30 days | 602,716 |
| Retired in the last 30 days (offline or cleaned up) | 306,200 |
| Top-level domains represented | 717 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 27.7 % |
| Domains containing hyphens | 28.6 % |
| Average domain length | 21.0 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 25 – Dec 24 (UTC)"
    x-axis ["25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 52164, 72648, 8074, 0, 0, 0]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 24 (UTC)"
    x-axis ["17", "18", "19", "20", "21", "22", "23", "24"]
    y-axis "domains"
    line [589978, 819754, 750821, 763147, 585343, 585343, 580599, 628056]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-24 | 0 | 10,643 |
| 2026-12-23 | 0 | 4,568 |
| 2026-12-22 | 0 | 0 |
| 2026-12-21 | 8,074 | 5,758 |
| 2026-12-20 | 72,648 | 17,691 |
| 2026-12-19 | 52,164 | 115,340 |
| 2026-12-18 | 387,077 | 122,034 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 197,005 | 31.4 % | ████████████████████ |
| 2 | `.dev` | 41,575 | 6.6 % | ████ |
| 3 | `.app` | 32,511 | 5.2 % | ███ |
| 4 | `.org` | 31,180 | 5.0 % | ███ |
| 5 | `.io` | 28,165 | 4.5 % | ███ |
| 6 | `.shop` | 26,114 | 4.2 % | ███ |
| 7 | `.click` | 23,717 | 3.8 % | ██ |
| 8 | `.digital` | 20,501 | 3.3 % | ██ |
| 9 | `.net` | 17,248 | 2.7 % | ██ |
| 10 | `.xyz` | 16,433 | 2.6 % | ██ |
| 11 | `.top` | 10,290 | 1.6 % | █ |
| 12 | `.info` | 9,503 | 1.5 % | █ |
| 13 | `.cn` | 7,480 | 1.2 % | █ |
| 14 | `.me` | 7,097 | 1.1 % | █ |
| 15 | `.live` | 7,072 | 1.1 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 197005
    ".dev" : 41575
    ".app" : 32511
    ".org" : 31180
    ".io" : 28165
    "other" : 297620
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| Coinbase | 5,465 | ████████████████████ |
| MetaMask | 3,975 | ███████████████ |
| Google | 3,266 | ████████████ |
| WhatsApp | 3,064 | ███████████ |
| Amazon | 2,422 | █████████ |
| Meta / Facebook | 2,251 | ████████ |
| Apple / iCloud | 2,055 | ████████ |
| PayPal | 1,788 | ███████ |
| Microsoft / Office 365 | 1,731 | ██████ |
| Instagram | 1,339 | █████ |
| Netflix | 1,258 | █████ |
| Ledger | 1,011 | ████ |
| OpenSea | 932 | ███ |
| Trust Wallet | 570 | ██ |
| LinkedIn | 506 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 6,733 | ████████████████████ |
| `wallet` | 4,911 | ███████████████ |
| `service` | 3,928 | ████████████ |
| `casino` | 3,156 | █████████ |
| `support` | 3,100 | █████████ |
| `trade` | 2,902 | █████████ |
| `auth` | 2,690 | ████████ |
| `help` | 2,660 | ████████ |
| `account` | 2,569 | ████████ |
| `secure` | 2,229 | ███████ |
| `invest` | 2,083 | ██████ |
| `update` | 1,997 | ██████ |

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
