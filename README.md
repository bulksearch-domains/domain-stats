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

## 2026-12-02

**418,142,696** registered domain names across 1,433 extensions.
676,043 names were added, 5,383 dropped and 583,806 newly registered that day.

The 50 largest extensions by count (every extension is in the files):

| Rank | Extension | Count | Share | Count from | Added | Dropped | Newly registered |
|---:|---|---:|---:|---|---:|---:|---:|
| 1 | .com | 173,215,331 | 41.42% | bulksearch.domains | 179,443 | 2,128 | 177,110 |
| 2 | .cn | 20,768,082 | 4.97% | registered: CNNIC 57th statistical report, 2025-12-31 | 84,172 | 31 | 54,060 |
| 3 | .de | 18,466,274 | 4.42% | registered: [DENIC statistics](https://www.denic.de/fileadmin/denic-domainstatistics/denic-domainstatistics-DE_en.csv), 2026-11-30 | 9,602 | 1 | 9,601 |
| 4 | .net | 12,844,241 | 3.07% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/net/net-transactions-202608-en.csv), 2026-08-31 | 9,344 | 299 | 9,188 |
| 5 | .org | 12,737,569 | 3.05% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/org/org-transactions-202608-en.csv), 2026-08-31 | 10,929 | 72 | 10,782 |
| 6 | .xyz | 12,008,784 | 2.87% | bulksearch.domains | 31,148 | 72 | 31,123 |
| 7 | .uk | 10,849,508 | 2.59% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 9,314 | 198 | 7,408 |
| 8 | .top | 7,186,031 | 1.72% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/top/top-transactions-202608-en.csv), 2026-08-31 | 21,119 | 121 | 20,975 |
| 9 | .nl | 6,234,346 | 1.49% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 4,289 | 0 | 3,129 |
| 10 | .br | 6,062,799 | 1.45% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 8,338 | 0 | 6,472 |
| 11 | .ru | 5,887,585 | 1.41% | bulksearch.domains | 9,007 | 0 | 4,792 |
| 12 | .info | 5,568,119 | 1.33% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/info/info-transactions-202608-en.csv), 2026-08-31 | 3,676 | 0 | 3,675 |
| 13 | .shop | 4,955,686 | 1.19% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/shop/shop-transactions-202608-en.csv), 2026-08-31 | 13,571 | 11 | 13,571 |
| 14 | .fr | 4,827,994 | 1.15% | registered: [the registry's published list](https://www.afnic.fr/produits-services/services-associes/donnees-partagees/), 2026-12-02 | 4,490 | 2 | 4,400 |
| 15 | .au | 4,430,752 | 1.06% | registered: auDA Registry Monthly Stats, 2026-10-31 | 2,387 | 18 | 2,387 |
| 16 | .online | 4,096,740 | 0.98% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/online/online-transactions-202608-en.csv), 2026-08-31 | 10,558 | 65 | 10,459 |
| 17 | .in | 3,900,000 | 0.93% | registered: NIXI, 2026-06-30 | 4,918 | 3 | 3,934 |
| 18 | .ca | 3,696,861 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 3,873 | 9 | 3,088 |
| 19 | .it | 3,681,717 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 3,609 | 0 | 3,039 |
| 20 | .eu | 3,678,248 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 5,199 | 0 | 5,199 |
| 21 | .co | 3,385,330 | 0.81% | bulksearch.domains | 12,579 | 3 | 12,169 |
| 22 | .cc | 2,846,468 | 0.68% | bulksearch.domains | 9,273 | 0 | 8,242 |
| 23 | .ch | 2,699,128 | 0.65% | registered: [SWITCH statistics](https://www.nic.ch/statistics-data/domains_ch_monthly.csv), 2026-11-15 | 1,693 | 1 | 1,378 |
| 24 | .pl | 2,525,208 | 0.60% | bulksearch.domains | 5,832 | 3 | 2,427 |
| 25 | .store | 2,340,256 | 0.56% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/store/store-transactions-202608-en.csv), 2026-08-31 | 6,158 | 27 | 6,117 |
| 26 | .es | 2,277,694 | 0.54% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,680 | 0 | 1,680 |
| 27 | .site | 2,216,821 | 0.53% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/site/site-transactions-202608-en.csv), 2026-08-31 | 4,985 | 20 | 4,953 |
| 28 | .vip | 2,067,422 | 0.49% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/vip/vip-transactions-202608-en.csv), 2026-08-31 | 3,857 | 203 | 3,855 |
| 29 | .app | 1,985,492 | 0.47% | bulksearch.domains | 6,185 | 14 | 6,161 |
| 30 | .jp | 1,920,778 | 0.46% | registered: [JPRS statistics](https://jprs.co.jp/en/stat/), 2026-12-01 | 2,655 | 0 | 761 |
| 31 | .us | 1,858,827 | 0.44% | registered: NTIA usTLD monthly report, 2026-07-31 | 1,678 | 1,021 | 1,306 |
| 32 | .be | 1,717,971 | 0.41% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 938 | 0 | 938 |
| 33 | .cz | 1,620,741 | 0.39% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 958 | 0 | 461 |
| 34 | .at | 1,550,950 | 0.37% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,043 | 1 | 525 |
| 35 | .se | 1,526,317 | 0.37% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 965 | 4 | 956 |
| 36 | .ai | 1,478,887 | 0.35% | bulksearch.domains | 2,221 | 1 | 1,743 |
| 37 | .io | 1,405,527 | 0.34% | bulksearch.domains | 1,978 | 0 | 1,735 |
| 38 | .biz | 1,344,305 | 0.32% | bulksearch.domains | 1,824 | 17 | 1,810 |
| 39 | .dk | 1,307,838 | 0.31% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 518 | 0 | 437 |
| 40 | .za | 1,291,160 | 0.31% | bulksearch.domains | 1,160 | 0 | 952 |
| 41 | .pro | 1,286,526 | 0.31% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/pro/pro-transactions-202608-en.csv), 2026-08-31 | 1,892 | 0 | 1,892 |
| 42 | .sbs | 1,226,423 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/sbs/sbs-transactions-202608-en.csv), 2026-08-31 | 1,505 | 3 | 1,492 |
| 43 | .bond | 1,214,320 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/bond/bond-transactions-202608-en.csv), 2026-08-31 | 539 | 12 | 538 |
| 44 | .lol | 1,205,319 | 0.29% | bulksearch.domains | 6,999 | 9 | 6,994 |
| 45 | .me | 1,182,994 | 0.28% | bulksearch.domains | 6,866 | 0 | 4,804 |
| 46 | .id | 1,078,367 | 0.26% | bulksearch.domains | 3,323 | 0 | 2,483 |
| 47 | .ir | 1,016,326 | 0.24% | bulksearch.domains | 9,034 | 0 | 9,034 |
| 48 | .mx | 980,482 | 0.23% | bulksearch.domains | 2,576 | 0 | 864 |
| 49 | .click | 975,154 | 0.23% | bulksearch.domains | 2,148 | 1 | 2,123 |
| 50 | .tr | 918,713 | 0.22% | bulksearch.domains | 5,964 | 0 | 5,964 |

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
