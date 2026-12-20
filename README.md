# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-748%2C634-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-23%2C708-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--20_13%3A33_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-20 13:33 UTC</sub>

| | |
|---|---:|
| Active domains | **748,634** |
| Added in the last 24 hours | 23,708 |
| Added in the last 7 days | 532,215 |
| Added in the last 30 days | 532,215 |
| Retired in the last 30 days (offline or cleaned up) | 278,727 |
| Top-level domains represented | 721 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 29.4 % |
| Domains containing hyphens | 24.9 % |
| Average domain length | 20.1 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 21 – Dec 20 (UTC)"
    x-axis ["21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 52164, 10221]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 20 (UTC)"
    x-axis ["17", "18", "19", "20"]
    y-axis "domains"
    line [589978, 819754, 750821, 748634]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-20 | 10,221 | 11,187 |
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
| 1 | `.com` | 239,883 | 32.0 % | ████████████████████ |
| 2 | `.xyz` | 38,994 | 5.2 % | ███ |
| 3 | `.app` | 31,875 | 4.3 % | ███ |
| 4 | `.org` | 29,647 | 4.0 % | ██ |
| 5 | `.io` | 29,146 | 3.9 % | ██ |
| 6 | `.shop` | 27,977 | 3.7 % | ██ |
| 7 | `.click` | 26,690 | 3.6 % | ██ |
| 8 | `.dev` | 24,390 | 3.3 % | ██ |
| 9 | `.digital` | 21,793 | 2.9 % | ██ |
| 10 | `.top` | 21,721 | 2.9 % | ██ |
| 11 | `.net` | 20,474 | 2.7 % | ██ |
| 12 | `.cn` | 12,803 | 1.7 % | █ |
| 13 | `.cc` | 11,556 | 1.5 % | █ |
| 14 | `.info` | 11,043 | 1.5 % | █ |
| 15 | `.live` | 8,128 | 1.1 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 239883
    ".xyz" : 38994
    ".app" : 31875
    ".org" : 29647
    ".io" : 29146
    "other" : 379089
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| WhatsApp | 5,233 | ████████████████████ |
| Coinbase | 5,001 | ███████████████████ |
| MetaMask | 3,359 | █████████████ |
| Google | 3,303 | █████████████ |
| Amazon | 2,774 | ███████████ |
| Apple / iCloud | 2,396 | █████████ |
| Meta / Facebook | 2,258 | █████████ |
| Microsoft / Office 365 | 1,759 | ███████ |
| PayPal | 1,684 | ██████ |
| Netflix | 1,397 | █████ |
| Instagram | 1,346 | █████ |
| Ledger | 887 | ███ |
| OpenSea | 886 | ███ |
| Telegram | 605 | ██ |
| Trust Wallet | 518 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 7,593 | ████████████████████ |
| `casino` | 7,137 | ███████████████████ |
| `wallet` | 4,367 | ████████████ |
| `service` | 4,227 | ███████████ |
| `trade` | 3,165 | ████████ |
| `support` | 2,591 | ███████ |
| `bet` | 2,556 | ███████ |
| `account` | 2,537 | ███████ |
| `help` | 2,400 | ██████ |
| `invest` | 2,315 | ██████ |
| `auth` | 2,262 | ██████ |
| `secure` | 2,259 | ██████ |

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
