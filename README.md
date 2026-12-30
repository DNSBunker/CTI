# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-648%2C673-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-0-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--30_00%3A26_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6c757d?style=flat-square)

A DNS blocklist for domains associated with phishing, malware delivery, scams and fraud. Automated checks can make mistakes. Review the [listing policy](#listing-policy) and [report false positives](#false-positives) to help improve coverage.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-30 00:26 UTC</sub>

| | |
|---|---:|
| Active domains | **648,673** |
| Added in the last 24 hours | 0 |
| Added in the last 7 days | 0 |
| Added in the last 30 days | 602,716 |
| Retired in the last 30 days (offline or cleaned up) | 329,423 |
| Top-level domains represented | 723 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 28.5 % |
| Domains containing hyphens | 28.7 % |
| Average domain length | 21.1 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Dec 1 – Dec 30 (UTC)"
    x-axis ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30"]
    y-axis "domains" 0 --> 500000
    bar [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 82753, 387077, 52164, 72648, 8074, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Dec 17 – Dec 30 (UTC)"
    x-axis ["17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30"]
    y-axis "domains"
    line [589978, 819754, 750821, 763147, 585343, 585343, 580599, 628019, 631186, 634637, 639137, 643340, 648599, 648673]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-30 | 0 | 78 |
| 2026-12-29 | 0 | 3,481 |
| 2026-12-28 | 0 | 4,174 |
| 2026-12-27 | 0 | 3,662 |
| 2026-12-26 | 0 | 4,640 |
| 2026-12-25 | 0 | 6,832 |
| 2026-12-24 | 0 | 10,999 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 205,234 | 31.6 % | ████████████████████ |
| 2 | `.dev` | 47,419 | 7.3 % | █████ |
| 3 | `.app` | 32,710 | 5.0 % | ███ |
| 4 | `.org` | 31,617 | 4.9 % | ███ |
| 5 | `.io` | 28,362 | 4.4 % | ███ |
| 6 | `.click` | 23,313 | 3.6 % | ██ |
| 7 | `.shop` | 23,029 | 3.6 % | ██ |
| 8 | `.digital` | 19,757 | 3.0 % | ██ |
| 9 | `.net` | 17,844 | 2.8 % | ██ |
| 10 | `.xyz` | 17,499 | 2.7 % | ██ |
| 11 | `.top` | 11,322 | 1.7 % | █ |
| 12 | `.info` | 9,478 | 1.5 % | █ |
| 13 | `.website` | 9,337 | 1.4 % | █ |
| 14 | `.cn` | 7,920 | 1.2 % | █ |
| 15 | `.me` | 7,751 | 1.2 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 205234
    ".dev" : 47419
    ".app" : 32710
    ".org" : 31617
    ".io" : 28362
    "other" : 303331
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| Coinbase | 5,670 | ████████████████████ |
| MetaMask | 4,078 | ██████████████ |
| Google | 3,423 | ████████████ |
| WhatsApp | 3,348 | ████████████ |
| Amazon | 2,426 | █████████ |
| Meta / Facebook | 2,341 | ████████ |
| Apple / iCloud | 2,073 | ███████ |
| PayPal | 1,905 | ███████ |
| Microsoft / Office 365 | 1,880 | ███████ |
| Instagram | 1,419 | █████ |
| Netflix | 1,298 | █████ |
| Ledger | 1,021 | ████ |
| OpenSea | 965 | ███ |
| Trust Wallet | 594 | ██ |
| LinkedIn | 542 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 6,965 | ████████████████████ |
| `wallet` | 5,207 | ███████████████ |
| `service` | 4,073 | ████████████ |
| `casino` | 3,208 | █████████ |
| `support` | 3,189 | █████████ |
| `trade` | 2,882 | ████████ |
| `secure` | 2,817 | ████████ |
| `help` | 2,729 | ████████ |
| `auth` | 2,720 | ████████ |
| `account` | 2,572 | ███████ |
| `invest` | 2,026 | ██████ |
| `update` | 1,868 | █████ |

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
