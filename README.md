# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-531%2C903-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-9%2C768-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--17_14%3A56_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-17 14:56 UTC</sub>

| | |
|---|---:|
| Active domains | **531,903** |
| Added in the last 24 hours | 9,768 |
| Added in the last 7 days | 9,768 |
| Added in the last 30 days | 9,768 |
| Retired in the last 30 days (offline or cleaned up) | 16,589 |
| Top-level domains represented | 716 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 23.6 % |
| Domains containing hyphens | 20.1 % |
| Average domain length | 19.0 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 18 – Dec 17 (UTC)"
    x-axis ["18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17"]
    y-axis "domains" 0 --> 12000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 9768]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-17 | 9,768 | 16,589 |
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
| 1 | `.com` | 178,530 | 33.6 % | ████████████████████ |
| 2 | `.click` | 25,755 | 4.8 % | ███ |
| 3 | `.shop` | 24,509 | 4.6 % | ███ |
| 4 | `.digital` | 21,402 | 4.0 % | ██ |
| 5 | `.net` | 20,219 | 3.8 % | ██ |
| 6 | `.org` | 16,800 | 3.2 % | ██ |
| 7 | `.xyz` | 16,630 | 3.1 % | ██ |
| 8 | `.top` | 14,949 | 2.8 % | ██ |
| 9 | `.info` | 10,439 | 2.0 % | █ |
| 10 | `.cc` | 9,370 | 1.8 % | █ |
| 11 | `.dev` | 9,122 | 1.7 % | █ |
| 12 | `.app` | 8,497 | 1.6 % | █ |
| 13 | `.sbs` | 8,452 | 1.6 % | █ |
| 14 | `.cn` | 7,642 | 1.4 % | █ |
| 15 | `.live` | 7,342 | 1.4 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 178530
    ".click" : 25755
    ".shop" : 24509
    ".digital" : 21402
    ".net" : 20219
    "other" : 261488
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| WhatsApp | 3,541 | ████████████████████ |
| Google | 3,428 | ███████████████████ |
| Coinbase | 2,178 | ████████████ |
| Apple / iCloud | 2,065 | ████████████ |
| Meta / Facebook | 1,607 | █████████ |
| PayPal | 1,602 | █████████ |
| MetaMask | 1,191 | ███████ |
| Microsoft / Office 365 | 1,144 | ██████ |
| Amazon | 1,124 | ██████ |
| Instagram | 760 | ████ |
| Netflix | 685 | ████ |
| LinkedIn | 471 | ███ |
| Trust Wallet | 443 | ███ |
| Telegram | 428 | ██ |
| Spotify | 295 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `casino` | 3,708 | ████████████████████ |
| `service` | 2,946 | ████████████████ |
| `login` | 2,860 | ███████████████ |
| `trade` | 2,823 | ███████████████ |
| `invest` | 2,224 | ████████████ |
| `bet` | 1,600 | █████████ |
| `update` | 1,424 | ████████ |
| `wallet` | 1,398 | ████████ |
| `support` | 1,274 | ███████ |
| `secure` | 1,223 | ███████ |
| `account` | 1,134 | ██████ |
| `connect` | 880 | █████ |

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
