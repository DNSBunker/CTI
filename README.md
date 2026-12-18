# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-823%2C769-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-334%2C155-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--18_12%3A27_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-18 12:27 UTC</sub>

| | |
|---|---:|
| Active domains | **823,769** |
| Added in the last 24 hours | 334,155 |
| Added in the last 7 days | 341,947 |
| Added in the last 30 days | 341,947 |
| Retired in the last 30 days (offline or cleaned up) | 37,321 |
| Top-level domains represented | 730 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 30.9 % |
| Domains containing hyphens | 25.2 % |
| Average domain length | 21.0 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 19 – Dec 18 (UTC)"
    x-axis ["19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18"]
    y-axis "domains" 0 --> 300000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 259194]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 18 (UTC)"
    x-axis ["17", "18"]
    y-axis "domains"
    line [589978, 823769]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-18 | 259,194 | 7,155 |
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
| 1 | `.com` | 245,868 | 29.8 % | ████████████████████ |
| 2 | `.org` | 56,706 | 6.9 % | █████ |
| 3 | `.xyz` | 42,961 | 5.2 % | ███ |
| 4 | `.app` | 33,230 | 4.0 % | ███ |
| 5 | `.shop` | 29,526 | 3.6 % | ██ |
| 6 | `.dev` | 29,432 | 3.6 % | ██ |
| 7 | `.click` | 26,903 | 3.3 % | ██ |
| 8 | `.io` | 26,845 | 3.3 % | ██ |
| 9 | `.top` | 24,555 | 3.0 % | ██ |
| 10 | `.net` | 23,387 | 2.8 % | ██ |
| 11 | `.digital` | 21,818 | 2.6 % | ██ |
| 12 | `.cc` | 17,994 | 2.2 % | █ |
| 13 | `.cn` | 12,672 | 1.5 % | █ |
| 14 | `.info` | 11,295 | 1.4 % | █ |
| 15 | `.cloud` | 11,198 | 1.4 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 245868
    ".org" : 56706
    ".xyz" : 42961
    ".app" : 33230
    ".shop" : 29526
    "other" : 415478
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| WhatsApp | 5,255 | ████████████████████ |
| Coinbase | 4,640 | ██████████████████ |
| Google | 3,689 | ██████████████ |
| MetaMask | 2,886 | ███████████ |
| Amazon | 2,603 | ██████████ |
| Apple / iCloud | 2,500 | ██████████ |
| Meta / Facebook | 2,241 | █████████ |
| Microsoft / Office 365 | 1,908 | ███████ |
| PayPal | 1,676 | ██████ |
| Netflix | 1,428 | █████ |
| Instagram | 1,345 | █████ |
| Ledger | 877 | ███ |
| OpenSea | 823 | ███ |
| Telegram | 585 | ██ |
| Trust Wallet | 530 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 7,576 | ████████████████████ |
| `casino` | 6,797 | ██████████████████ |
| `service` | 4,284 | ███████████ |
| `wallet` | 3,832 | ██████████ |
| `update` | 3,675 | ██████████ |
| `trade` | 3,220 | █████████ |
| `account` | 2,683 | ███████ |
| `bet` | 2,481 | ███████ |
| `support` | 2,455 | ██████ |
| `invest` | 2,389 | ██████ |
| `auth` | 2,363 | ██████ |
| `secure` | 2,335 | ██████ |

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
