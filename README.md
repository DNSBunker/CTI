# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-707%2C969-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-23%2C801-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--20_13%3A45_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-20 13:45 UTC</sub>

| | |
|---|---:|
| Active domains | **707,969** |
| Added in the last 24 hours | 23,801 |
| Added in the last 7 days | 532,308 |
| Added in the last 30 days | 532,308 |
| Retired in the last 30 days (offline or cleaned up) | 278,824 |
| Top-level domains represented | 717 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 28.8 % |
| Domains containing hyphens | 25.8 % |
| Average domain length | 20.4 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 21 – Dec 20 (UTC)"
    x-axis ["21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 52164, 10314]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 20 (UTC)"
    x-axis ["17", "18", "19", "20"]
    y-axis "domains"
    line [589978, 819754, 750821, 707969]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-20 | 10,314 | 11,284 |
| 2026-12-19 | 52,164 | 115,340 |
| 2026-12-18 | 387,077 | 122,034 |
| 2026-12-17 | 82,753 | 30,166 |
| 2026-12-16 | 0 | 0 |
| 2026-12-15 | 0 | 0 |
| 2026-12-14 | 0 | 0 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 223,469 | 31.6 % | ████████████████████ |
| 2 | `.xyz` | 37,546 | 5.3 % | ███ |
| 3 | `.app` | 31,774 | 4.5 % | ███ |
| 4 | `.io` | 29,036 | 4.1 % | ███ |
| 5 | `.org` | 28,619 | 4.0 % | ███ |
| 6 | `.shop` | 27,719 | 3.9 % | ██ |
| 7 | `.click` | 26,379 | 3.7 % | ██ |
| 8 | `.dev` | 24,378 | 3.4 % | ██ |
| 9 | `.digital` | 21,567 | 3.0 % | ██ |
| 10 | `.net` | 18,932 | 2.7 % | ██ |
| 11 | `.top` | 13,587 | 1.9 % | █ |
| 12 | `.cn` | 12,624 | 1.8 % | █ |
| 13 | `.cc` | 10,985 | 1.6 % | █ |
| 14 | `.info` | 10,607 | 1.5 % | █ |
| 15 | `.live` | 7,798 | 1.1 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 223469
    ".xyz" : 37546
    ".app" : 31774
    ".io" : 29036
    ".org" : 28619
    "other" : 357525
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| WhatsApp | 5,040 | ████████████████████ |
| Coinbase | 4,998 | ████████████████████ |
| MetaMask | 3,359 | █████████████ |
| Google | 3,271 | █████████████ |
| Amazon | 2,742 | ███████████ |
| Apple / iCloud | 2,259 | █████████ |
| Meta / Facebook | 2,232 | █████████ |
| Microsoft / Office 365 | 1,727 | ███████ |
| PayPal | 1,655 | ███████ |
| Netflix | 1,376 | █████ |
| Instagram | 1,338 | █████ |
| OpenSea | 886 | ████ |
| Ledger | 885 | ████ |
| Telegram | 592 | ██ |
| Trust Wallet | 517 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 7,541 | ████████████████████ |
| `casino` | 7,098 | ███████████████████ |
| `wallet` | 4,350 | ████████████ |
| `service` | 4,088 | ███████████ |
| `trade` | 3,089 | ████████ |
| `support` | 2,543 | ███████ |
| `account` | 2,492 | ███████ |
| `help` | 2,394 | ██████ |
| `auth` | 2,251 | ██████ |
| `invest` | 2,251 | ██████ |
| `secure` | 2,196 | ██████ |
| `bet` | 2,056 | █████ |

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
