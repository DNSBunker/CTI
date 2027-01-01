# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-668%2C225-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-10%2C919-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2027--01--01_22%3A51_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2027-01-01 22:51 UTC</sub>

| | |
|---|---:|
| Active domains | **668,225** |
| Added in the last 24 hours | 10,919 |
| Added in the last 7 days | 70,623 |
| Added in the last 30 days | 739,748 |
| Retired in the last 30 days (offline or cleaned up) | 341,275 |
| Top-level domains represented | 724 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 28.6 % |
| Domains containing hyphens | 28.8 % |
| Average domain length | 21.1 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Dec 3 – Jan 1 (UTC)"
    x-axis ["3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "31", "1"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 52164, 72648, 8074, 0, 49543, 7776, 9090, 7592, 8091, 8117, 8125, 10013, 18333, 10352]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Jan 1 (UTC)"
    x-axis ["17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "31", "1"]
    y-axis "domains"
    line [589978, 819754, 750821, 763147, 585343, 585343, 580599, 628019, 631186, 634637, 639137, 643340, 648599, 652733, 662208, 668225]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2027-01-01 | 10,352 | 2,644 |
| 2026-12-31 | 18,333 | 4,644 |
| 2026-12-30 | 10,013 | 4,642 |
| 2026-12-29 | 8,125 | 3,481 |
| 2026-12-28 | 8,117 | 4,174 |
| 2026-12-27 | 8,091 | 3,662 |
| 2026-12-26 | 7,592 | 4,640 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 210,647 | 31.5 % | ████████████████████ |
| 2 | `.dev` | 54,040 | 8.1 % | █████ |
| 3 | `.app` | 32,841 | 4.9 % | ███ |
| 4 | `.org` | 31,263 | 4.7 % | ███ |
| 5 | `.io` | 27,748 | 4.2 % | ███ |
| 6 | `.shop` | 23,364 | 3.5 % | ██ |
| 7 | `.click` | 23,185 | 3.5 % | ██ |
| 8 | `.digital` | 19,184 | 2.9 % | ██ |
| 9 | `.net` | 18,215 | 2.7 % | ██ |
| 10 | `.xyz` | 17,901 | 2.7 % | ██ |
| 11 | `.top` | 11,646 | 1.7 % | █ |
| 12 | `.website` | 11,162 | 1.7 % | █ |
| 13 | `.info` | 9,495 | 1.4 % | █ |
| 14 | `.cn` | 8,278 | 1.2 % | █ |
| 15 | `.me` | 8,246 | 1.2 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 210647
    ".dev" : 54040
    ".app" : 32841
    ".org" : 31263
    ".io" : 27748
    "other" : 311686
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| Coinbase | 5,713 | ████████████████████ |
| MetaMask | 4,132 | ██████████████ |
| WhatsApp | 4,102 | ██████████████ |
| Google | 3,568 | ████████████ |
| Meta / Facebook | 2,485 | █████████ |
| Amazon | 2,447 | █████████ |
| Apple / iCloud | 2,114 | ███████ |
| PayPal | 1,978 | ███████ |
| Microsoft / Office 365 | 1,935 | ███████ |
| Instagram | 1,476 | █████ |
| Netflix | 1,326 | █████ |
| Ledger | 1,045 | ████ |
| OpenSea | 984 | ███ |
| Trust Wallet | 602 | ██ |
| LinkedIn | 578 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 7,044 | ████████████████████ |
| `wallet` | 5,364 | ███████████████ |
| `service` | 4,194 | ████████████ |
| `support` | 3,343 | █████████ |
| `casino` | 3,256 | █████████ |
| `trade` | 2,881 | ████████ |
| `help` | 2,775 | ████████ |
| `auth` | 2,741 | ████████ |
| `account` | 2,629 | ███████ |
| `secure` | 2,371 | ███████ |
| `invest` | 1,994 | ██████ |
| `claim` | 1,956 | ██████ |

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
