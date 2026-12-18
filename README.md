# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-885%2C668-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-423%2C003-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--18_16%3A13_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-18 16:13 UTC</sub>

| | |
|---|---:|
| Active domains | **885,668** |
| Added in the last 24 hours | 423,003 |
| Added in the last 7 days | 433,168 |
| Added in the last 30 days | 433,168 |
| Retired in the last 30 days (offline or cleaned up) | 48,416 |
| Top-level domains represented | 732 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 32.8 % |
| Domains containing hyphens | 25.5 % |
| Average domain length | 21.7 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 19 – Dec 18 (UTC)"
    x-axis ["19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18"]
    y-axis "domains" 0 --> 400000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 350415]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 18 (UTC)"
    x-axis ["17", "18"]
    y-axis "domains"
    line [589978, 885668]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-18 | 350,415 | 18,250 |
| 2026-12-17 | 82,753 | 30,166 |
| 2026-12-16 | 0 | 0 |
| 2026-12-15 | 0 | 0 |
| 2026-12-14 | 0 | 0 |
| 2026-12-13 | 0 | 0 |
| 2026-12-12 | 0 | 0 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 248,788 | 28.1 % | ████████████████████ |
| 2 | `.org` | 75,958 | 8.6 % | ██████ |
| 3 | `.xyz` | 45,431 | 5.1 % | ████ |
| 4 | `.app` | 34,414 | 3.9 % | ███ |
| 5 | `.dev` | 32,994 | 3.7 % | ███ |
| 6 | `.io` | 30,465 | 3.4 % | ██ |
| 7 | `.shop` | 29,618 | 3.3 % | ██ |
| 8 | `.top` | 29,383 | 3.3 % | ██ |
| 9 | `.click` | 26,735 | 3.0 % | ██ |
| 10 | `.net` | 23,282 | 2.6 % | ██ |
| 11 | `.digital` | 21,664 | 2.4 % | ██ |
| 12 | `.cc` | 21,303 | 2.4 % | ██ |
| 13 | `.cloud` | 19,916 | 2.2 % | ██ |
| 14 | `.cn` | 14,557 | 1.6 % | █ |
| 15 | `.site` | 12,317 | 1.4 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 248788
    ".org" : 75958
    ".xyz" : 45431
    ".app" : 34414
    ".dev" : 32994
    "other" : 448083
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| WhatsApp | 5,112 | ████████████████████ |
| Coinbase | 4,639 | ██████████████████ |
| Google | 3,599 | ██████████████ |
| MetaMask | 3,082 | ████████████ |
| Amazon | 2,638 | ██████████ |
| Apple / iCloud | 2,542 | ██████████ |
| Meta / Facebook | 2,286 | █████████ |
| Microsoft / Office 365 | 1,922 | ████████ |
| PayPal | 1,677 | ███████ |
| Netflix | 1,634 | ██████ |
| Instagram | 1,358 | █████ |
| Ledger | 904 | ████ |
| OpenSea | 857 | ███ |
| Telegram | 588 | ██ |
| Trust Wallet | 528 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 8,234 | ████████████████████ |
| `casino` | 6,836 | █████████████████ |
| `update` | 4,559 | ███████████ |
| `service` | 4,362 | ███████████ |
| `wallet` | 4,121 | ██████████ |
| `trade` | 3,291 | ████████ |
| `account` | 2,810 | ███████ |
| `secure` | 2,613 | ██████ |
| `support` | 2,573 | ██████ |
| `bet` | 2,497 | ██████ |
| `auth` | 2,489 | ██████ |
| `invest` | 2,379 | ██████ |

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
