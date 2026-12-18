# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-592%2C428-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-88%2C464-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--18_01%3A20_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-18 01:20 UTC</sub>

| | |
|---|---:|
| Active domains | **592,428** |
| Added in the last 24 hours | 88,464 |
| Added in the last 7 days | 88,464 |
| Added in the last 30 days | 88,464 |
| Retired in the last 30 days (offline or cleaned up) | 32,921 |
| Top-level domains represented | 720 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 24.3 % |
| Domains containing hyphens | 19.9 % |
| Average domain length | 18.9 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 19 – Dec 18 (UTC)"
    x-axis ["19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18"]
    y-axis "domains" 0 --> 100000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 5711]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 18 (UTC)"
    x-axis ["17", "18"]
    y-axis "domains"
    line [589978, 592428]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-18 | 5,711 | 2,755 |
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
| 1 | `.com` | 196,592 | 33.2 % | ████████████████████ |
| 2 | `.xyz` | 31,899 | 5.4 % | ███ |
| 3 | `.click` | 26,220 | 4.4 % | ███ |
| 4 | `.shop` | 25,420 | 4.3 % | ███ |
| 5 | `.digital` | 21,578 | 3.6 % | ██ |
| 6 | `.net` | 21,035 | 3.6 % | ██ |
| 7 | `.org` | 20,596 | 3.5 % | ██ |
| 8 | `.top` | 16,469 | 2.8 % | ██ |
| 9 | `.info` | 10,806 | 1.8 % | █ |
| 10 | `.cc` | 10,665 | 1.8 % | █ |
| 11 | `.dev` | 10,376 | 1.8 % | █ |
| 12 | `.cn` | 8,998 | 1.5 % | █ |
| 13 | `.app` | 8,732 | 1.5 % | █ |
| 14 | `.sbs` | 8,110 | 1.4 % | █ |
| 15 | `.live` | 7,629 | 1.3 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 196592
    ".xyz" : 31899
    ".click" : 26220
    ".shop" : 25420
    ".digital" : 21578
    "other" : 290719
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| WhatsApp | 4,738 | ████████████████████ |
| Google | 3,422 | ██████████████ |
| Apple / iCloud | 2,171 | █████████ |
| Coinbase | 2,132 | █████████ |
| Meta / Facebook | 1,644 | ███████ |
| PayPal | 1,591 | ███████ |
| Amazon | 1,180 | █████ |
| MetaMask | 1,176 | █████ |
| Microsoft / Office 365 | 1,152 | █████ |
| Instagram | 774 | ███ |
| Netflix | 758 | ███ |
| Telegram | 537 | ██ |
| LinkedIn | 473 | ██ |
| Trust Wallet | 430 | ██ |
| TikTok | 321 | █ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `casino` | 5,077 | ████████████████████ |
| `login` | 3,473 | ██████████████ |
| `service` | 3,105 | ████████████ |
| `trade` | 3,001 | ████████████ |
| `invest` | 2,289 | █████████ |
| `bet` | 2,032 | ████████ |
| `update` | 1,619 | ██████ |
| `wallet` | 1,440 | ██████ |
| `support` | 1,354 | █████ |
| `secure` | 1,345 | █████ |
| `account` | 1,191 | █████ |
| `track` | 1,041 | ████ |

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
