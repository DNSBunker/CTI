# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-673%2C446-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-11%2C770-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2027--01--02_11%3A23_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2027-01-02 11:23 UTC</sub>

| | |
|---|---:|
| Active domains | **673,446** |
| Added in the last 24 hours | 11,770 |
| Added in the last 7 days | 70,460 |
| Added in the last 30 days | 747,177 |
| Retired in the last 30 days (offline or cleaned up) | 342,569 |
| Top-level domains represented | 725 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 28.7 % |
| Domains containing hyphens | 28.8 % |
| Average domain length | 21.1 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Dec 4 – Jan 2 (UTC)"
    x-axis ["4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "31", "1", "2"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 52164, 72648, 8074, 0, 49543, 7776, 9090, 7592, 8091, 8117, 8125, 10013, 18333, 11201, 6580]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Jan 2 (UTC)"
    x-axis ["17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "31", "1", "2"]
    y-axis "domains"
    line [589978, 819754, 750821, 763147, 585343, 585343, 580599, 628019, 631186, 634637, 639137, 643340, 648599, 652733, 662208, 668822, 673446]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2027-01-02 | 6,580 | 1,212 |
| 2027-01-01 | 11,201 | 2,726 |
| 2026-12-31 | 18,333 | 4,644 |
| 2026-12-30 | 10,013 | 4,642 |
| 2026-12-29 | 8,125 | 3,481 |
| 2026-12-28 | 8,117 | 4,174 |
| 2026-12-27 | 8,091 | 3,662 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 211,638 | 31.4 % | ████████████████████ |
| 2 | `.dev` | 55,487 | 8.2 % | █████ |
| 3 | `.app` | 32,843 | 4.9 % | ███ |
| 4 | `.org` | 31,324 | 4.7 % | ███ |
| 5 | `.io` | 27,760 | 4.1 % | ███ |
| 6 | `.shop` | 23,996 | 3.6 % | ██ |
| 7 | `.click` | 23,250 | 3.5 % | ██ |
| 8 | `.digital` | 19,221 | 2.9 % | ██ |
| 9 | `.net` | 18,288 | 2.7 % | ██ |
| 10 | `.xyz` | 17,961 | 2.7 % | ██ |
| 11 | `.top` | 11,815 | 1.8 % | █ |
| 12 | `.website` | 11,450 | 1.7 % | █ |
| 13 | `.info` | 9,526 | 1.4 % | █ |
| 14 | `.cn` | 8,388 | 1.2 % | █ |
| 15 | `.me` | 8,325 | 1.2 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 211638
    ".dev" : 55487
    ".app" : 32843
    ".org" : 31324
    ".io" : 27760
    "other" : 314394
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| Coinbase | 5,715 | ████████████████████ |
| WhatsApp | 4,242 | ███████████████ |
| MetaMask | 4,149 | ███████████████ |
| Google | 3,601 | █████████████ |
| Meta / Facebook | 2,507 | █████████ |
| Amazon | 2,447 | █████████ |
| Apple / iCloud | 2,121 | ███████ |
| PayPal | 1,996 | ███████ |
| Microsoft / Office 365 | 1,938 | ███████ |
| Instagram | 1,490 | █████ |
| Netflix | 1,333 | █████ |
| Ledger | 1,044 | ████ |
| OpenSea | 994 | ███ |
| Trust Wallet | 604 | ██ |
| LinkedIn | 582 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 7,064 | ████████████████████ |
| `wallet` | 5,410 | ███████████████ |
| `service` | 4,212 | ████████████ |
| `support` | 3,379 | ██████████ |
| `casino` | 3,258 | █████████ |
| `trade` | 2,888 | ████████ |
| `help` | 2,787 | ████████ |
| `auth` | 2,750 | ████████ |
| `account` | 2,639 | ███████ |
| `secure` | 2,390 | ███████ |
| `invest` | 1,994 | ██████ |
| `claim` | 1,987 | ██████ |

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
