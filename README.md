# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-810%2C584-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-382%2C254-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--19_01%3A45_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-19 01:45 UTC</sub>

| | |
|---|---:|
| Active domains | **810,584** |
| Added in the last 24 hours | 382,254 |
| Added in the last 7 days | 473,391 |
| Added in the last 30 days | 473,391 |
| Retired in the last 30 days (offline or cleaned up) | 163,580 |
| Top-level domains represented | 729 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 32.1 % |
| Domains containing hyphens | 24.1 % |
| Average domain length | 20.5 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 20 – Dec 19 (UTC)"
    x-axis ["20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 3561]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 19 (UTC)"
    x-axis ["17", "18", "19"]
    y-axis "domains"
    line [589978, 819754, 810584]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-19 | 3,561 | 11,380 |
| 2026-12-18 | 387,077 | 122,034 |
| 2026-12-17 | 82,753 | 30,166 |
| 2026-12-16 | 0 | 0 |
| 2026-12-15 | 0 | 0 |
| 2026-12-14 | 0 | 0 |
| 2026-12-13 | 0 | 0 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 248,719 | 30.7 % | ████████████████████ |
| 2 | `.xyz` | 42,562 | 5.3 % | ███ |
| 3 | `.app` | 32,172 | 4.0 % | ███ |
| 4 | `.top` | 31,985 | 3.9 % | ███ |
| 5 | `.org` | 30,514 | 3.8 % | ██ |
| 6 | `.io` | 29,866 | 3.7 % | ██ |
| 7 | `.shop` | 28,817 | 3.6 % | ██ |
| 8 | `.click` | 26,540 | 3.3 % | ██ |
| 9 | `.dev` | 25,752 | 3.2 % | ██ |
| 10 | `.cloud` | 23,012 | 2.8 % | ██ |
| 11 | `.digital` | 21,663 | 2.7 % | ██ |
| 12 | `.net` | 21,107 | 2.6 % | ██ |
| 13 | `.cn` | 14,999 | 1.9 % | █ |
| 14 | `.cc` | 12,252 | 1.5 % | █ |
| 15 | `.info` | 11,224 | 1.4 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 248719
    ".xyz" : 42562
    ".app" : 32172
    ".top" : 31985
    ".org" : 30514
    "other" : 424632
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| Coinbase | 5,021 | ████████████████████ |
| WhatsApp | 4,991 | ████████████████████ |
| Google | 3,396 | ██████████████ |
| MetaMask | 3,366 | █████████████ |
| Amazon | 2,696 | ███████████ |
| Apple / iCloud | 2,446 | ██████████ |
| Meta / Facebook | 2,242 | █████████ |
| Microsoft / Office 365 | 1,769 | ███████ |
| PayPal | 1,623 | ██████ |
| Netflix | 1,388 | ██████ |
| Instagram | 1,344 | █████ |
| OpenSea | 885 | ████ |
| Ledger | 879 | ████ |
| Telegram | 584 | ██ |
| Trust Wallet | 518 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 7,996 | ████████████████████ |
| `casino` | 6,707 | █████████████████ |
| `wallet` | 4,357 | ███████████ |
| `service` | 4,235 | ███████████ |
| `update` | 3,477 | █████████ |
| `trade` | 3,195 | ████████ |
| `account` | 2,578 | ██████ |
| `support` | 2,561 | ██████ |
| `bet` | 2,492 | ██████ |
| `help` | 2,415 | ██████ |
| `invest` | 2,321 | ██████ |
| `auth` | 2,318 | ██████ |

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
