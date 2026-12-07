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

## 2026-12-04

**418,950,797** registered domain names across 1,433 extensions.
659,904 names were added, 9,576 dropped and 576,849 newly registered that day.

The 50 largest extensions by count (every extension is in the files):

| Rank | Extension | Count | Share | Count from | Added | Dropped | Newly registered |
|---:|---|---:|---:|---|---:|---:|---:|
| 1 | .com | 173,532,823 | 41.42% | bulksearch.domains | 151,504 | 4,437 | 149,428 |
| 2 | .cn | 20,768,082 | 4.96% | registered: CNNIC 57th statistical report, 2025-12-31 | 86,658 | 23 | 25,391 |
| 3 | .de | 18,466,274 | 4.41% | registered: [DENIC statistics](https://www.denic.de/fileadmin/denic-domainstatistics/denic-domainstatistics-DE_en.csv), 2026-11-30 | 10,834 | 0 | 10,834 |
| 4 | .net | 12,844,241 | 3.07% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/net/net-transactions-202608-en.csv), 2026-08-31 | 9,373 | 271 | 9,240 |
| 5 | .org | 12,737,569 | 3.04% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/org/org-transactions-202608-en.csv), 2026-08-31 | 8,613 | 55 | 8,491 |
| 6 | .xyz | 12,258,588 | 2.93% | bulksearch.domains | 167,637 | 120 | 167,394 |
| 7 | .uk | 10,849,508 | 2.59% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 7,561 | 0 | 5,148 |
| 8 | .top | 7,186,031 | 1.72% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/top/top-transactions-202608-en.csv), 2026-08-31 | 20,252 | 244 | 20,163 |
| 9 | .nl | 6,234,346 | 1.49% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 2,178 | 0 | 1,741 |
| 10 | .br | 6,062,799 | 1.45% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 6,745 | 1 | 5,147 |
| 11 | .ru | 5,896,431 | 1.41% | bulksearch.domains | 3,931 | 0 | 3,362 |
| 12 | .info | 5,568,119 | 1.33% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/info/info-transactions-202608-en.csv), 2026-08-31 | 3,214 | 166 | 3,200 |
| 13 | .shop | 4,955,686 | 1.18% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/shop/shop-transactions-202608-en.csv), 2026-08-31 | 12,653 | 11 | 12,653 |
| 14 | .fr | 4,836,501 | 1.15% | registered: [the registry's published list](https://www.afnic.fr/produits-services/services-associes/donnees-partagees/), 2026-12-04 | 3,833 | 4 | 3,763 |
| 15 | .au | 4,430,752 | 1.06% | registered: auDA Registry Monthly Stats, 2026-10-31 | 3,000 | 16 | 3,000 |
| 16 | .online | 4,096,740 | 0.98% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/online/online-transactions-202608-en.csv), 2026-08-31 | 8,811 | 80 | 8,743 |
| 17 | .in | 3,900,000 | 0.93% | registered: NIXI, 2026-06-30 | 3,793 | 0 | 2,916 |
| 18 | .ca | 3,696,861 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 2,253 | 7 | 1,895 |
| 19 | .it | 3,681,717 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,370 | 0 | 1,147 |
| 20 | .eu | 3,678,248 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,275 | 0 | 1,275 |
| 21 | .co | 3,407,622 | 0.81% | bulksearch.domains | 13,669 | 3 | 13,336 |
| 22 | .cc | 2,861,308 | 0.68% | bulksearch.domains | 6,852 | 0 | 5,645 |
| 23 | .ch | 2,699,128 | 0.64% | registered: [SWITCH statistics](https://www.nic.ch/statistics-data/domains_ch_monthly.csv), 2026-11-15 | 1,253 | 3 | 1,034 |
| 24 | .pl | 2,529,473 | 0.60% | bulksearch.domains | 1,764 | 8 | 1,506 |
| 25 | .store | 2,340,256 | 0.56% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/store/store-transactions-202608-en.csv), 2026-08-31 | 4,773 | 33 | 4,733 |
| 26 | .es | 2,277,694 | 0.54% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,006 | 0 | 1,006 |
| 27 | .site | 2,216,821 | 0.53% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/site/site-transactions-202608-en.csv), 2026-08-31 | 4,760 | 47 | 4,731 |
| 28 | .vip | 2,067,422 | 0.49% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/vip/vip-transactions-202608-en.csv), 2026-08-31 | 3,062 | 261 | 3,056 |
| 29 | .app | 1,997,747 | 0.48% | bulksearch.domains | 5,518 | 23 | 5,493 |
| 30 | .jp | 1,920,778 | 0.46% | registered: [JPRS statistics](https://jprs.co.jp/en/stat/), 2026-12-01 | 571 | 0 | 482 |
| 31 | .us | 1,858,827 | 0.44% | registered: NTIA usTLD monthly report, 2026-07-31 | 1,173 | 2,707 | 957 |
| 32 | .be | 1,717,971 | 0.41% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 546 | 0 | 546 |
| 33 | .cz | 1,620,741 | 0.39% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 734 | 0 | 338 |
| 34 | .at | 1,550,950 | 0.37% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 423 | 0 | 340 |
| 35 | .se | 1,526,317 | 0.36% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 625 | 1 | 615 |
| 36 | .ai | 1,482,547 | 0.35% | bulksearch.domains | 1,883 | 0 | 1,567 |
| 37 | .io | 1,409,241 | 0.34% | bulksearch.domains | 2,053 | 0 | 1,483 |
| 38 | .biz | 1,352,517 | 0.32% | bulksearch.domains | 4,914 | 12 | 4,887 |
| 39 | .dk | 1,307,838 | 0.31% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 251 | 1 | 193 |
| 40 | .za | 1,292,973 | 0.31% | bulksearch.domains | 670 | 1 | 545 |
| 41 | .pro | 1,286,526 | 0.31% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/pro/pro-transactions-202608-en.csv), 2026-08-31 | 1,605 | 172 | 1,587 |
| 42 | .sbs | 1,226,423 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/sbs/sbs-transactions-202608-en.csv), 2026-08-31 | 923 | 5 | 904 |
| 43 | .bond | 1,214,320 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/bond/bond-transactions-202608-en.csv), 2026-08-31 | 642 | 4 | 639 |
| 44 | .lol | 1,207,091 | 0.29% | bulksearch.domains | 821 | 16 | 816 |
| 45 | .me | 1,199,703 | 0.29% | bulksearch.domains | 6,848 | 1 | 3,170 |
| 46 | .id | 1,084,215 | 0.26% | bulksearch.domains | 2,659 | 0 | 2,252 |
| 47 | .ir | 1,023,702 | 0.24% | bulksearch.domains | 2,322 | 0 | 2,321 |
| 48 | .mx | 982,226 | 0.23% | bulksearch.domains | 769 | 0 | 609 |
| 49 | .click | 979,120 | 0.23% | bulksearch.domains | 1,435 | 2 | 1,361 |
| 50 | .tr | 920,565 | 0.22% | bulksearch.domains | 887 | 0 | 887 |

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
