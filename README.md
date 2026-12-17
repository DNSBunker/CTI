# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-586%2C935-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-78%2C761-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--17_22%3A48_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-17 22:48 UTC</sub>

| | |
|---|---:|
| Active domains | **586,935** |
| Added in the last 24 hours | 78,761 |
| Added in the last 7 days | 78,761 |
| Added in the last 30 days | 78,761 |
| Retired in the last 30 days (offline or cleaned up) | 29,524 |
| Top-level domains represented | 717 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 24.1 % |
| Domains containing hyphens | 20.0 % |
| Average domain length | 18.8 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 18 – Dec 17 (UTC)"
    x-axis ["18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17"]
    y-axis "domains" 0 --> 100000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 78761]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-17 | 78,761 | 29,524 |
| 2026-12-16 | 0 | 0 |
| 2026-12-15 | 0 | 0 |
| 2026-12-14 | 0 | 0 |
| 2026-12-13 | 0 | 0 |
| 2026-12-12 | 0 | 0 |
| 2026-12-11 | 0 | 0 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 196,073 | 33.4 % | ████████████████████ |
| 2 | `.xyz` | 30,177 | 5.1 % | ███ |
| 3 | `.click` | 26,266 | 4.5 % | ███ |
| 4 | `.shop` | 25,476 | 4.3 % | ███ |
| 5 | `.digital` | 21,571 | 3.7 % | ██ |
| 6 | `.net` | 21,119 | 3.6 % | ██ |
| 7 | `.org` | 19,349 | 3.3 % | ██ |
| 8 | `.top` | 16,343 | 2.8 % | ██ |
| 9 | `.info` | 10,818 | 1.8 % | █ |
| 10 | `.cc` | 10,481 | 1.8 % | █ |
| 11 | `.dev` | 10,313 | 1.8 % | █ |
| 12 | `.cn` | 8,933 | 1.5 % | █ |
| 13 | `.app` | 8,708 | 1.5 % | █ |
| 14 | `.sbs` | 8,112 | 1.4 % | █ |
| 15 | `.live` | 7,632 | 1.3 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 196073
    ".xyz" : 30177
    ".click" : 26266
    ".shop" : 25476
    ".digital" : 21571
    "other" : 287372
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| WhatsApp | 4,708 | ████████████████████ |
| Google | 3,438 | ███████████████ |
| Apple / iCloud | 2,191 | █████████ |
| Coinbase | 2,164 | █████████ |
| Meta / Facebook | 1,649 | ███████ |
| PayPal | 1,599 | ███████ |
| MetaMask | 1,187 | █████ |
| Amazon | 1,186 | █████ |
| Microsoft / Office 365 | 1,152 | █████ |
| Instagram | 773 | ███ |
| Netflix | 753 | ███ |
| Telegram | 534 | ██ |
| LinkedIn | 472 | ██ |
| Trust Wallet | 435 | ██ |
| TikTok | 324 | █ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `casino` | 5,077 | ████████████████████ |
| `login` | 3,444 | ██████████████ |
| `service` | 3,115 | ████████████ |
| `trade` | 2,991 | ████████████ |
| `invest` | 2,283 | █████████ |
| `bet` | 2,028 | ████████ |
| `update` | 1,567 | ██████ |
| `wallet` | 1,455 | ██████ |
| `support` | 1,360 | █████ |
| `secure` | 1,335 | █████ |
| `account` | 1,185 | █████ |
| `track` | 1,007 | ████ |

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
