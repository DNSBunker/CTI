# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-654%2C835-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-10%2C839-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--31_03%3A44_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-31 03:44 UTC</sub>

| | |
|---|---:|
| Active domains | **654,835** |
| Added in the last 24 hours | 10,839 |
| Added in the last 7 days | 53,918 |
| Added in the last 30 days | 713,953 |
| Retired in the last 30 days (offline or cleaned up) | 334,549 |
| Top-level domains represented | 724 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 28.5 % |
| Domains containing hyphens | 28.8 % |
| Average domain length | 21.1 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Dec 2 – Dec 31 (UTC)"
    x-axis ["2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "31"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 52164, 72648, 8074, 0, 49543, 7776, 9090, 7592, 8091, 8117, 8125, 10013, 2890]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 31 (UTC)"
    x-axis ["17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "31"]
    y-axis "domains"
    line [589978, 819754, 750821, 763147, 585343, 585343, 580599, 628019, 631186, 634637, 639137, 643340, 648599, 652733, 654835]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-31 | 2,890 | 562 |
| 2026-12-30 | 10,013 | 4,642 |
| 2026-12-29 | 8,125 | 3,481 |
| 2026-12-28 | 8,117 | 4,174 |
| 2026-12-27 | 8,091 | 3,662 |
| 2026-12-26 | 7,592 | 4,640 |
| 2026-12-25 | 9,090 | 6,832 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 207,298 | 31.7 % | ████████████████████ |
| 2 | `.dev` | 49,434 | 7.5 % | █████ |
| 3 | `.app` | 32,744 | 5.0 % | ███ |
| 4 | `.org` | 31,075 | 4.7 % | ███ |
| 5 | `.io` | 28,286 | 4.3 % | ███ |
| 6 | `.click` | 23,248 | 3.6 % | ██ |
| 7 | `.shop` | 22,686 | 3.5 % | ██ |
| 8 | `.digital` | 19,467 | 3.0 % | ██ |
| 9 | `.net` | 17,987 | 2.7 % | ██ |
| 10 | `.xyz` | 17,640 | 2.7 % | ██ |
| 11 | `.top` | 11,484 | 1.8 % | █ |
| 12 | `.website` | 10,122 | 1.5 % | █ |
| 13 | `.info` | 9,451 | 1.4 % | █ |
| 14 | `.cn` | 8,066 | 1.2 % | █ |
| 15 | `.me` | 7,906 | 1.2 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 207298
    ".dev" : 49434
    ".app" : 32744
    ".org" : 31075
    ".io" : 28286
    "other" : 305998
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| Coinbase | 5,680 | ████████████████████ |
| MetaMask | 4,104 | ██████████████ |
| WhatsApp | 3,668 | █████████████ |
| Google | 3,465 | ████████████ |
| Amazon | 2,450 | █████████ |
| Meta / Facebook | 2,391 | ████████ |
| Apple / iCloud | 2,080 | ███████ |
| PayPal | 1,936 | ███████ |
| Microsoft / Office 365 | 1,934 | ███████ |
| Instagram | 1,452 | █████ |
| Netflix | 1,306 | █████ |
| Ledger | 1,019 | ████ |
| OpenSea | 970 | ███ |
| Trust Wallet | 600 | ██ |
| LinkedIn | 556 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 6,991 | ████████████████████ |
| `wallet` | 5,244 | ███████████████ |
| `service` | 4,103 | ████████████ |
| `casino` | 3,238 | █████████ |
| `support` | 3,215 | █████████ |
| `trade` | 2,873 | ████████ |
| `help` | 2,734 | ████████ |
| `auth` | 2,722 | ████████ |
| `account` | 2,589 | ███████ |
| `secure` | 2,319 | ███████ |
| `invest` | 2,012 | ██████ |
| `update` | 1,850 | █████ |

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
