# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-780%2C017-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-281%2C494-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--18_09%3A42_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-18 09:42 UTC</sub>

| | |
|---|---:|
| Active domains | **780,017** |
| Added in the last 24 hours | 281,494 |
| Added in the last 7 days | 287,650 |
| Added in the last 30 days | 287,650 |
| Retired in the last 30 days (offline or cleaned up) | 36,266 |
| Top-level domains represented | 724 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 29.4 % |
| Domains containing hyphens | 25.5 % |
| Average domain length | 20.7 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 19 – Dec 18 (UTC)"
    x-axis ["19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18"]
    y-axis "domains" 0 --> 250000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 204897]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 18 (UTC)"
    x-axis ["17", "18"]
    y-axis "domains"
    line [589978, 780017]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-18 | 204,897 | 6,100 |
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
| 1 | `.com` | 241,699 | 31.0 % | ████████████████████ |
| 2 | `.org` | 45,353 | 5.8 % | ████ |
| 3 | `.xyz` | 41,309 | 5.3 % | ███ |
| 4 | `.app` | 33,114 | 4.2 % | ███ |
| 5 | `.dev` | 29,278 | 3.8 % | ██ |
| 6 | `.shop` | 29,205 | 3.7 % | ██ |
| 7 | `.click` | 26,762 | 3.4 % | ██ |
| 8 | `.io` | 25,244 | 3.2 % | ██ |
| 9 | `.net` | 22,915 | 2.9 % | ██ |
| 10 | `.top` | 22,290 | 2.9 % | ██ |
| 11 | `.digital` | 21,778 | 2.8 % | ██ |
| 12 | `.cc` | 14,100 | 1.8 % | █ |
| 13 | `.info` | 11,195 | 1.4 % | █ |
| 14 | `.cn` | 10,190 | 1.3 % | █ |
| 15 | `.sbs` | 8,502 | 1.1 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 241699
    ".org" : 45353
    ".xyz" : 41309
    ".app" : 33114
    ".dev" : 29278
    "other" : 389264
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| WhatsApp | 5,186 | ████████████████████ |
| Coinbase | 4,644 | ██████████████████ |
| Google | 3,603 | ██████████████ |
| MetaMask | 2,885 | ███████████ |
| Amazon | 2,599 | ██████████ |
| Apple / iCloud | 2,468 | ██████████ |
| Meta / Facebook | 2,240 | █████████ |
| Microsoft / Office 365 | 1,894 | ███████ |
| PayPal | 1,673 | ██████ |
| Netflix | 1,410 | █████ |
| Instagram | 1,345 | █████ |
| Ledger | 869 | ███ |
| OpenSea | 824 | ███ |
| Telegram | 579 | ██ |
| Trust Wallet | 530 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 7,286 | ████████████████████ |
| `casino` | 6,703 | ██████████████████ |
| `service` | 4,228 | ████████████ |
| `wallet` | 3,829 | ███████████ |
| `trade` | 3,167 | █████████ |
| `update` | 2,783 | ████████ |
| `account` | 2,617 | ███████ |
| `bet` | 2,464 | ███████ |
| `support` | 2,415 | ███████ |
| `invest` | 2,369 | ███████ |
| `secure` | 2,198 | ██████ |
| `auth` | 2,114 | ██████ |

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
