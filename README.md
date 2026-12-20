# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-748%2C273-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-38%2C955-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--20_06%3A01_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-20 06:01 UTC</sub>

| | |
|---|---:|
| Active domains | **748,273** |
| Added in the last 24 hours | 38,955 |
| Added in the last 7 days | 526,968 |
| Added in the last 30 days | 526,968 |
| Retired in the last 30 days (offline or cleaned up) | 274,323 |
| Top-level domains represented | 721 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 29.3 % |
| Domains containing hyphens | 24.9 % |
| Average domain length | 20.1 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 21 – Dec 20 (UTC)"
    x-axis ["21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 52164, 4974]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 20 (UTC)"
    x-axis ["17", "18", "19", "20"]
    y-axis "domains"
    line [589978, 819754, 750821, 748273]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-20 | 4,974 | 6,783 |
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
| 1 | `.com` | 240,280 | 32.1 % | ████████████████████ |
| 2 | `.xyz` | 39,139 | 5.2 % | ███ |
| 3 | `.app` | 31,892 | 4.3 % | ███ |
| 4 | `.org` | 29,631 | 4.0 % | ██ |
| 5 | `.io` | 28,979 | 3.9 % | ██ |
| 6 | `.shop` | 28,107 | 3.8 % | ██ |
| 7 | `.click` | 26,660 | 3.6 % | ██ |
| 8 | `.dev` | 24,278 | 3.2 % | ██ |
| 9 | `.digital` | 21,783 | 2.9 % | ██ |
| 10 | `.top` | 21,728 | 2.9 % | ██ |
| 11 | `.net` | 20,501 | 2.7 % | ██ |
| 12 | `.cn` | 12,807 | 1.7 % | █ |
| 13 | `.cc` | 11,530 | 1.5 % | █ |
| 14 | `.info` | 11,066 | 1.5 % | █ |
| 15 | `.live` | 8,130 | 1.1 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 240280
    ".xyz" : 39139
    ".app" : 31892
    ".org" : 29631
    ".io" : 28979
    "other" : 378352
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| WhatsApp | 5,276 | ████████████████████ |
| Coinbase | 5,012 | ███████████████████ |
| MetaMask | 3,359 | █████████████ |
| Google | 3,301 | █████████████ |
| Amazon | 2,763 | ██████████ |
| Apple / iCloud | 2,399 | █████████ |
| Meta / Facebook | 2,259 | █████████ |
| Microsoft / Office 365 | 1,758 | ███████ |
| PayPal | 1,687 | ██████ |
| Netflix | 1,398 | █████ |
| Instagram | 1,345 | █████ |
| OpenSea | 886 | ███ |
| Ledger | 882 | ███ |
| Telegram | 602 | ██ |
| Trust Wallet | 516 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 7,600 | ████████████████████ |
| `casino` | 7,110 | ███████████████████ |
| `wallet` | 4,371 | ████████████ |
| `service` | 4,220 | ███████████ |
| `trade` | 3,164 | ████████ |
| `support` | 2,592 | ███████ |
| `bet` | 2,553 | ███████ |
| `account` | 2,541 | ███████ |
| `help` | 2,397 | ██████ |
| `invest` | 2,319 | ██████ |
| `auth` | 2,261 | ██████ |
| `secure` | 2,229 | ██████ |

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
