# xRuffKez CTI (Cyber Threat Intelligence)

![Active domains](https://img.shields.io/badge/active_domains-714%2C820-c0392b?style=flat-square) ![Added 24h](https://img.shields.io/badge/added_%2824_h%29-26%2C030-e67e22?style=flat-square) ![Updated](https://img.shields.io/badge/updated-2026--12--06_23%3A49_UTC-2c7be5?style=flat-square) ![License](https://img.shields.io/badge/license-CC0--1.0-6c757d?style=flat-square)

A continuously maintained blocklist of **active malicious domains**: phishing, malware delivery, scams, fraudulent shops and investment schemes, and the infrastructure behind them. Every entry is verified before it is published, and removed again once it is offline or no longer malicious, so the list stays current instead of growing forever.

> [!TIP]
> Subscribe to one of the files below in your DNS filter, ad blocker or resolver. The lists are refreshed several times per hour; polling every 1 to 6 hours is plenty.

## At a glance

<sub>as of 2026-12-06 23:49 UTC</sub>

| | |
|---|---:|
| Active domains | **714,820** |
| Added in the last 24 hours | 26,030 |
| Added in the last 7 days | 201,773 |
| Added in the last 30 days | 3,377,695 |
| Retired in the last 30 days (offline or cleaned up) | 272,898 |
| Top-level domains represented | 704 |
| Internationalized (IDN / punycode) domains | 0.1 % |
| Domains containing digits | 28.4 % |
| Domains containing hyphens | 29.8 % |
| Average domain length | 20.8 characters |

## Activity, last 30 days

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#c0392b"}}}}%%
xychart-beta
    title "New domains per day, Nov 7 – Dec 6 (UTC)"
    x-axis ["7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6"]
    y-axis "domains" 0 --> 1200000
    bar [87546, 58360, 41156, 47623, 52549, 48149, 19581, 19803, 20986, 19995, 16913, 418, 20356, 721638, 302590, 102224, 1065553, 232121, 90433, 33730, 114377, 34920, 24901, 10065, 20330, 55014, 32053, 32625, 25656, 26030]
```

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#2c7be5"}}}}%%
xychart-beta
    title "Active domains on the list, Nov 7 – Dec 6 (UTC)"
    x-axis ["7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "1", "2", "3", "4", "5", "6"]
    y-axis "domains"
    line [346388, 396638, 382009, 418143, 355765, 344361, 334208, 339933, 354999, 368552, 379552, 379894, 376537, 1059296, 1334519, 1422467, 1477941, 537165, 617721, 638075, 733171, 726959, 682704, 684961, 696269, 736187, 757052, 690568, 704463, 714820]
```

<details><summary>Last 7 days as a table</summary>

| Day (UTC) | Added | Retired |
|---|---:|---:|
| 2026-12-06 | 26,030 | 10,374 |
| 2026-12-05 | 25,656 | 7,395 |
| 2026-12-04 | 32,625 | 9,870 |
| 2026-12-03 | 32,053 | 8,355 |
| 2026-12-02 | 55,014 | 12,157 |
| 2026-12-01 | 20,330 | 7,001 |
| 2026-11-30 | 10,065 | 7,083 |

</details>

## Top-level domains

| # | TLD | Domains | Share | |
|---:|---|---:|---:|---|
| 1 | `.com` | 232,202 | 32.5 % | ████████████████████ |
| 2 | `.app` | 48,458 | 6.8 % | ████ |
| 3 | `.io` | 37,700 | 5.3 % | ███ |
| 4 | `.org` | 33,071 | 4.6 % | ███ |
| 5 | `.click` | 26,507 | 3.7 % | ██ |
| 6 | `.shop` | 24,729 | 3.5 % | ██ |
| 7 | `.digital` | 20,402 | 2.9 % | ██ |
| 8 | `.net` | 20,203 | 2.8 % | ██ |
| 9 | `.dev` | 20,096 | 2.8 % | ██ |
| 10 | `.xyz` | 18,332 | 2.6 % | ██ |
| 11 | `.top` | 14,206 | 2.0 % | █ |
| 12 | `.cc` | 11,910 | 1.7 % | █ |
| 13 | `.info` | 11,369 | 1.6 % | █ |
| 14 | `.sbs` | 10,357 | 1.4 % | █ |
| 15 | `.me` | 10,348 | 1.4 % | █ |

```mermaid
pie showData title Share of the 5 most common TLDs
    ".com" : 232202
    ".app" : 48458
    ".io" : 37700
    ".org" : 33071
    ".click" : 26507
    "other" : 336882
```

## Most imitated brands

Listed domains whose name contains a well-known brand. Brand names are trademarks of their owners; the brands themselves are of course not listed.

| Brand | Domains | |
|---|---:|---|
| MetaMask | 7,345 | ████████████████████ |
| Coinbase | 6,159 | █████████████████ |
| WhatsApp | 5,847 | ████████████████ |
| Google | 3,422 | █████████ |
| Meta / Facebook | 2,564 | ███████ |
| Apple / iCloud | 2,469 | ███████ |
| Microsoft / Office 365 | 1,969 | █████ |
| Amazon | 1,908 | █████ |
| Netflix | 1,700 | █████ |
| PayPal | 1,634 | ████ |
| OpenSea | 1,587 | ████ |
| Instagram | 1,508 | ████ |
| Ledger | 696 | ██ |
| Telegram | 657 | ██ |
| Trust Wallet | 644 | ██ |

## Most common lure words

| Word | Domains | |
|---|---:|---|
| `login` | 8,939 | ████████████████████ |
| `casino` | 6,986 | ████████████████ |
| `wallet` | 6,677 | ███████████████ |
| `help` | 5,144 | ████████████ |
| `service` | 4,382 | ██████████ |
| `support` | 3,744 | ████████ |
| `trade` | 3,202 | ███████ |
| `secure` | 3,062 | ███████ |
| `account` | 2,970 | ███████ |
| `invest` | 2,393 | █████ |
| `connect` | 2,293 | █████ |
| `update` | 2,293 | █████ |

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

- **Verified before listing.** A domain is published only after it has been confirmed as active and malicious; suspicious-looking names alone are not enough.
- **Continuously re-verified.** Entries that go offline or are no longer malicious are removed automatically. The list reflects current threats, not history.
- **Precise.** Shared platforms (hosting, cloud, CDN, dynamic DNS) are never listed as a whole; only the individual hostname is.
- **Protected services.** Well-known legitimate services are on an allowlist and are never listed.

## False positives

Found a legitimate domain on the list? Please [open an issue](https://github.com/DNSBunker/CTI/issues/new?title=False%20positive%3A%20) with the domain and a short note why it is legitimate. Reports are reviewed with priority, and a confirmed false positive is removed from every file with the next update.

## Privacy

This project does not collect, store or publish any user data, queries or network metadata.

>[!NOTE]
>DNSBunker.org Resolvers User Data and Queries are NOT used by this CTI project by any means!

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/): to the extent possible under law, DNSBunker.org / xRuffKez has waived all copyright and related rights to these lists. Use, copy, modify and redistribute them freely, also commercially, without asking.  
SPDX-License-Identifier: CC0-1.0

---

Project: [dnsbunker.org](https://dnsbunker.org) · Repository: [github.com/DNSBunker/CTI](https://github.com/DNSBunker/CTI)
