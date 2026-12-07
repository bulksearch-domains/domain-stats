# Domain statistics from bulksearch.domains

How many domain names are registered under every extension (TLD), updated every day by
[bulksearch.domains](https://bulksearch.domains). 1,433 extensions, from `.com` to the smallest
country codes and brand TLDs, in two CSV files:

- [`domain-stats.csv`](domain-stats.csv): one line per extension, `tld,count`.
- [`domain-stats-detailed.csv`](domain-stats-detailed.csv): the count with what it rests on: the
  newest published registered and active figures with their source, link and date, our own counts,
  coverage, and the day's added, dropped and newly registered names.

Both files keep the same name and are replaced every day; the history is the git history (one
commit per day). Free to use under [CC BY 4.0](LICENSE), with credit and a link to
https://bulksearch.domains (see [Licence](#licence)).

## 2026-12-01

**417,745,425** registered domain names across 1,433 extensions.
676,456 names were added, 6,989 dropped and 591,966 newly registered that day.

The 50 largest extensions by count (every extension is in the files):

| Rank | Extension | Count | Share | Count from | Added | Dropped | Newly registered |
|---:|---|---:|---:|---|---:|---:|---:|
| 1 | .com | 173,037,961 | 41.42% | bulksearch.domains | 181,580 | 1,965 | 179,344 |
| 2 | .cn | 20,768,082 | 4.97% | registered: CNNIC 57th statistical report, 2025-12-31 | 84,379 | 0 | 45,150 |
| 3 | .de | 18,466,274 | 4.42% | registered: [DENIC statistics](https://www.denic.de/fileadmin/denic-domainstatistics/denic-domainstatistics-DE_en.csv), 2026-11-30 | 10,443 | 2 | 10,441 |
| 4 | .net | 12,844,241 | 3.07% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/net/net-transactions-202608-en.csv), 2026-08-31 | 9,621 | 269 | 9,471 |
| 5 | .org | 12,737,569 | 3.05% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/org/org-transactions-202608-en.csv), 2026-08-31 | 9,760 | 63 | 9,593 |
| 6 | .xyz | 11,977,711 | 2.87% | bulksearch.domains | 34,469 | 63 | 34,364 |
| 7 | .uk | 10,849,508 | 2.60% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 10,177 | 179 | 7,692 |
| 8 | .top | 7,186,031 | 1.72% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/top/top-transactions-202608-en.csv), 2026-08-31 | 16,459 | 64 | 16,397 |
| 9 | .nl | 6,234,346 | 1.49% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 3,840 | 0 | 2,949 |
| 10 | .br | 6,062,799 | 1.45% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 8,153 | 0 | 6,144 |
| 11 | .ru | 5,878,576 | 1.41% | bulksearch.domains | 6,379 | 0 | 4,876 |
| 12 | .info | 5,568,119 | 1.33% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/info/info-transactions-202608-en.csv), 2026-08-31 | 4,140 | 0 | 4,139 |
| 13 | .shop | 4,955,686 | 1.19% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/shop/shop-transactions-202608-en.csv), 2026-08-31 | 16,012 | 13 | 16,012 |
| 14 | .fr | 4,823,507 | 1.15% | registered: [the registry's published list](https://www.afnic.fr/produits-services/services-associes/donnees-partagees/), 2026-12-01 | 4,541 | 1 | 4,446 |
| 15 | .au | 4,430,752 | 1.06% | registered: auDA Registry Monthly Stats, 2026-10-31 | 2,328 | 20 | 2,328 |
| 16 | .online | 4,096,740 | 0.98% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/online/online-transactions-202608-en.csv), 2026-08-31 | 10,436 | 72 | 10,337 |
| 17 | .in | 3,900,000 | 0.93% | registered: NIXI, 2026-06-30 | 5,182 | 0 | 4,333 |
| 18 | .ca | 3,696,861 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 3,143 | 0 | 2,453 |
| 19 | .it | 3,681,717 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 3,641 | 1 | 3,273 |
| 20 | .eu | 3,678,248 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 2,669 | 0 | 2,669 |
| 21 | .co | 3,372,755 | 0.81% | bulksearch.domains | 32,156 | 2 | 29,425 |
| 22 | .cc | 2,837,179 | 0.68% | bulksearch.domains | 9,220 | 0 | 7,555 |
| 23 | .ch | 2,699,128 | 0.65% | registered: [SWITCH statistics](https://www.nic.ch/statistics-data/domains_ch_monthly.csv), 2026-11-15 | 1,499 | 3 | 1,238 |
| 24 | .pl | 2,519,379 | 0.60% | bulksearch.domains | 2,858 | 7 | 2,431 |
| 25 | .store | 2,340,256 | 0.56% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/store/store-transactions-202608-en.csv), 2026-08-31 | 5,328 | 34 | 5,284 |
| 26 | .es | 2,277,694 | 0.55% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 5,547 | 0 | 5,547 |
| 27 | .site | 2,216,821 | 0.53% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/site/site-transactions-202608-en.csv), 2026-08-31 | 5,328 | 16 | 5,290 |
| 28 | .vip | 2,067,422 | 0.49% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/vip/vip-transactions-202608-en.csv), 2026-08-31 | 3,382 | 245 | 3,355 |
| 29 | .app | 1,979,324 | 0.47% | bulksearch.domains | 6,443 | 14 | 6,408 |
| 30 | .jp | 1,920,778 | 0.46% | registered: [JPRS statistics](https://jprs.co.jp/en/stat/), 2026-12-01 | 2,813 | 0 | 776 |
| 31 | .us | 1,858,827 | 0.44% | registered: NTIA usTLD monthly report, 2026-07-31 | 1,727 | 178 | 1,431 |
| 32 | .be | 1,717,971 | 0.41% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 3,599 | 0 | 3,599 |
| 33 | .cz | 1,620,741 | 0.39% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 2,626 | 0 | 589 |
| 34 | .at | 1,550,950 | 0.37% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 3,171 | 0 | 1,497 |
| 35 | .se | 1,526,317 | 0.37% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,086 | 0 | 1,068 |
| 36 | .ai | 1,476,665 | 0.35% | bulksearch.domains | 1,764 | 0 | 1,479 |
| 37 | .io | 1,403,547 | 0.34% | bulksearch.domains | 1,931 | 0 | 1,747 |
| 38 | .biz | 1,342,499 | 0.32% | bulksearch.domains | 1,466 | 9 | 1,442 |
| 39 | .dk | 1,307,838 | 0.31% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 2,102 | 0 | 609 |
| 40 | .za | 1,289,998 | 0.31% | bulksearch.domains | 1,260 | 0 | 1,007 |
| 41 | .pro | 1,286,526 | 0.31% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/pro/pro-transactions-202608-en.csv), 2026-08-31 | 2,977 | 0 | 2,976 |
| 42 | .sbs | 1,226,423 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/sbs/sbs-transactions-202608-en.csv), 2026-08-31 | 3,663 | 40 | 3,646 |
| 43 | .bond | 1,214,320 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/bond/bond-transactions-202608-en.csv), 2026-08-31 | 837 | 1 | 837 |
| 44 | .lol | 1,198,331 | 0.29% | bulksearch.domains | 13,832 | 17 | 13,831 |
| 45 | .me | 1,176,130 | 0.28% | bulksearch.domains | 3,116 | 1 | 2,681 |
| 46 | .id | 1,075,044 | 0.26% | bulksearch.domains | 8,253 | 0 | 4,972 |
| 47 | .ir | 1,007,308 | 0.24% | bulksearch.domains | 4,085 | 1 | 4,085 |
| 48 | .mx | 977,907 | 0.23% | bulksearch.domains | 1,033 | 0 | 827 |
| 49 | .click | 973,004 | 0.23% | bulksearch.domains | 3,182 | 30 | 3,147 |
| 50 | .tr | 912,749 | 0.22% | bulksearch.domains | 1,095 | 0 | 1,095 |

## Files

| File | Content |
|---|---|
| `domain-stats.csv` | `tld`, `count`: one line per extension |
| `domain-stats-detailed.csv` | every column below |

In both files the first line after the header is `all` (every extension together), then the
extensions in alphabetical order.

A day runs from 14:00 UTC of its date to 14:00 UTC of the next day. The files of a day are
committed by about 17:00 UTC; the commit message names the day. An earlier day:
`git log --oneline -- domain-stats.csv`, then `git show <commit>:domain-stats-detailed.csv`.

## Columns of `domain-stats-detailed.csv`

| Column | Meaning |
|---|---|
| `tld` | the extension (A-label for internationalised ones, e.g. `xn--p1ai`), or `all` |
| `count` | our best figure for the registered names, by the rule below |
| `count_share` | `count` ÷ the `all` count |
| `count_basis` | which figure the count is: `registered_published`, `active_published` or `registered_measured` |
| `registered_published` | the newest published figure for the registered names (every name under management, in the DNS or not); empty when there is none |
| `registered_published_source` | who published it, e.g. `Verisign`, `ICANN monthly registry report`, `the registry's published list` |
| `registered_published_url` | where it is published |
| `registered_published_as_of` | the day the figure is for (YYYY-MM-DD) |
| `active_published` | the newest published figure for the active names (delegated: in the zone), usually the zone file itself; empty when there is none |
| `active_published_source`, `active_published_url`, `active_published_as_of` | as above |
| `registered_measured` | the names bulksearch.domains holds as registered at the end of the day |
| `active_measured` | of them, the names that are active (in the zone, or with nameservers at the registry) |
| `coverage_registered` | `registered_measured` ÷ `count`, at most 1 |
| `coverage_active` | `active_measured` ÷ `active_published`, at most 1; 1 when there is no published active figure |
| `added` | names that entered our set that day: new registrations, names that came back, and names we found for the first time |
| `dropped` | names that left our set that day (deleted at the registry) |
| `newly_registered` | names first seen that day, less those whose registry creation date is known and more than 7 days old |
| `type` | IANA type: `generic`, `country-code`, `sponsored`, `generic-restricted`, `infrastructure` |
| `registration` | `open`, `restricted` (only for some registrants), `closed` (brand and other closed TLDs) or `unknown` |
| `registry_operator` | the registry operator, from IANA |

On the `all` line `count`, the measured columns and the day's columns are sums over every
extension, both coverages are computed over the sums (each extension capped at 1), and the published
and descriptive columns are empty.

## How the count is made

For every extension we keep two kinds of figures, each for the **registered** names (every name
under management, whether it is in the DNS or not) and the **active** names (in the zone):

- **Published**: the newest figure published for it: the zone file (from ICANN's Centralized Zone
  Data Service for generic TLDs, or by zone transfer where a registry offers it), the registry's
  list of registered names, the registry's or Verisign's daily statistics, ICANN's monthly registry
  reports, CENTR's tables or a registry's report.
- **Measured**: our own count of the names we hold as registered, and of those that are active.

`count` takes the best of them:

1. When the newest published registered figure is at most **7 days** older than the day, `count` is
   that figure, or the published active figure when that is also at most 7 days old and larger. Our
   own count is not used then: it keeps a name for up to 60 days after it leaves a zone, until the
   registry confirms that it is gone, so it can run slightly above a current registry figure.
2. Otherwise (the published figure is older, like ICANN's monthly reports, which run about three
   months behind, or there is none), `count` is the **largest** of the published registered figure,
   the published active figure and our own registered count. An old figure misses the names
   registered since, the active figure misses names outside the zone, and our own count misses the
   names we have not found yet, so the largest is the closest.

`count_basis` names the figure used. `coverage_registered` shows how much of the count our own
data holds; it is below 1 only where a current registry figure is above our count.

## How we collect the data

Names enter our data from zone files (ICANN CZDS for every generic TLD that publishes one, zone
transfers where registries allow them), registries' published lists, certificate transparency logs,
our own DNS crawls and several other sources that help discover new names. No source decides on its
own: every name is checked against the registry (WHOIS or RDAP lookups of our own) or the DNS
(queries to the extension's authoritative nameservers), and a registry answer outranks the DNS.
A name that leaves a zone stays registered until the registry confirms that it is gone or 60 days
pass. Every day we measure our own accuracy against registry lookups on samples and against
popular-site lists. More: https://bulksearch.domains/docs/methodology.

## Licence

The data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may copy,
share and adapt it for any purpose, commercial included, provided you give credit to
**bulksearch.domains** with a link to https://bulksearch.domains, and say if you changed it. For
example:

> Domain statistics: [bulksearch.domains](https://bulksearch.domains), CC BY 4.0

Lists of the registered names themselves, WHOIS data and daily changes are available at
https://bulksearch.domains/data.
