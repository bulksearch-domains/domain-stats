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

## 2026-12-03

**418,526,522** registered domain names across 1,433 extensions.
618,765 names were added, 5,833 dropped and 568,447 newly registered that day.

The 50 largest extensions by count (every extension is in the files):

| Rank | Extension | Count | Share | Count from | Added | Dropped | Newly registered |
|---:|---|---:|---:|---|---:|---:|---:|
| 1 | .com | 173,385,768 | 41.43% | bulksearch.domains | 172,241 | 1,866 | 169,556 |
| 2 | .cn | 20,768,082 | 4.96% | registered: CNNIC 57th statistical report, 2025-12-31 | 67,785 | 149 | 41,057 |
| 3 | .de | 18,466,274 | 4.41% | registered: [DENIC statistics](https://www.denic.de/fileadmin/denic-domainstatistics/denic-domainstatistics-DE_en.csv), 2026-11-30 | 10,715 | 0 | 10,715 |
| 4 | .net | 12,844,241 | 3.07% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/net/net-transactions-202608-en.csv), 2026-08-31 | 11,351 | 293 | 11,222 |
| 5 | .org | 12,737,569 | 3.04% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/org/org-transactions-202608-en.csv), 2026-08-31 | 9,271 | 89 | 9,132 |
| 6 | .xyz | 12,091,103 | 2.89% | bulksearch.domains | 82,417 | 93 | 82,300 |
| 7 | .uk | 10,849,508 | 2.59% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 7,786 | 32 | 6,178 |
| 8 | .top | 7,186,031 | 1.72% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/top/top-transactions-202608-en.csv), 2026-08-31 | 10,366 | 155 | 10,292 |
| 9 | .nl | 6,234,346 | 1.49% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 2,849 | 0 | 2,299 |
| 10 | .br | 6,062,799 | 1.45% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 7,455 | 1 | 5,589 |
| 11 | .ru | 5,892,506 | 1.41% | bulksearch.domains | 4,919 | 0 | 4,254 |
| 12 | .info | 5,568,119 | 1.33% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/info/info-transactions-202608-en.csv), 2026-08-31 | 3,556 | 0 | 3,543 |
| 13 | .shop | 4,955,686 | 1.18% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/shop/shop-transactions-202608-en.csv), 2026-08-31 | 12,503 | 36 | 12,503 |
| 14 | .fr | 4,832,319 | 1.15% | registered: [the registry's published list](https://www.afnic.fr/produits-services/services-associes/donnees-partagees/), 2026-12-03 | 4,242 | 1 | 4,146 |
| 15 | .au | 4,430,752 | 1.06% | registered: auDA Registry Monthly Stats, 2026-10-31 | 1,973 | 11 | 1,973 |
| 16 | .online | 4,096,740 | 0.98% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/online/online-transactions-202608-en.csv), 2026-08-31 | 11,160 | 98 | 11,032 |
| 17 | .in | 3,900,000 | 0.93% | registered: NIXI, 2026-06-30 | 3,697 | 1 | 3,013 |
| 18 | .ca | 3,696,861 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 2,708 | 4 | 2,223 |
| 19 | .it | 3,681,717 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,659 | 0 | 1,462 |
| 20 | .eu | 3,678,248 | 0.88% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,644 | 0 | 1,644 |
| 21 | .co | 3,393,955 | 0.81% | bulksearch.domains | 8,624 | 1 | 8,045 |
| 22 | .cc | 2,854,454 | 0.68% | bulksearch.domains | 7,988 | 1 | 6,845 |
| 23 | .ch | 2,699,128 | 0.64% | registered: [SWITCH statistics](https://www.nic.ch/statistics-data/domains_ch_monthly.csv), 2026-11-15 | 1,529 | 7 | 1,202 |
| 24 | .pl | 2,527,717 | 0.60% | bulksearch.domains | 2,514 | 5 | 2,097 |
| 25 | .store | 2,340,256 | 0.56% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/store/store-transactions-202608-en.csv), 2026-08-31 | 5,705 | 26 | 5,673 |
| 26 | .es | 2,277,694 | 0.54% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,582 | 0 | 1,582 |
| 27 | .site | 2,216,821 | 0.53% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/site/site-transactions-202608-en.csv), 2026-08-31 | 6,408 | 48 | 6,387 |
| 28 | .vip | 2,067,422 | 0.49% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/vip/vip-transactions-202608-en.csv), 2026-08-31 | 2,650 | 8 | 2,648 |
| 29 | .app | 1,992,256 | 0.48% | bulksearch.domains | 6,775 | 16 | 6,757 |
| 30 | .jp | 1,920,778 | 0.46% | registered: [JPRS statistics](https://jprs.co.jp/en/stat/), 2026-12-01 | 847 | 0 | 674 |
| 31 | .us | 1,858,827 | 0.44% | registered: NTIA usTLD monthly report, 2026-07-31 | 1,490 | 2,397 | 1,215 |
| 32 | .be | 1,717,971 | 0.41% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 681 | 0 | 681 |
| 33 | .cz | 1,620,741 | 0.39% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 782 | 0 | 461 |
| 34 | .at | 1,550,950 | 0.37% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 813 | 1 | 693 |
| 35 | .se | 1,526,317 | 0.36% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,031 | 0 | 1,008 |
| 36 | .ai | 1,480,664 | 0.35% | bulksearch.domains | 1,777 | 0 | 1,496 |
| 37 | .io | 1,407,190 | 0.34% | bulksearch.domains | 1,664 | 1 | 1,440 |
| 38 | .biz | 1,347,617 | 0.32% | bulksearch.domains | 3,325 | 14 | 3,318 |
| 39 | .dk | 1,307,838 | 0.31% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 419 | 0 | 319 |
| 40 | .za | 1,292,304 | 0.31% | bulksearch.domains | 1,144 | 0 | 939 |
| 41 | .pro | 1,286,526 | 0.31% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/pro/pro-transactions-202608-en.csv), 2026-08-31 | 1,794 | 0 | 1,785 |
| 42 | .sbs | 1,226,423 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/sbs/sbs-transactions-202608-en.csv), 2026-08-31 | 1,619 | 3 | 1,603 |
| 43 | .bond | 1,214,320 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/bond/bond-transactions-202608-en.csv), 2026-08-31 | 575 | 0 | 573 |
| 44 | .lol | 1,206,286 | 0.29% | bulksearch.domains | 975 | 10 | 970 |
| 45 | .me | 1,192,856 | 0.29% | bulksearch.domains | 9,858 | 0 | 5,408 |
| 46 | .id | 1,081,556 | 0.26% | bulksearch.domains | 3,189 | 0 | 2,608 |
| 47 | .ir | 1,021,382 | 0.24% | bulksearch.domains | 5,042 | 2 | 5,042 |
| 48 | .mx | 981,457 | 0.23% | bulksearch.domains | 974 | 0 | 772 |
| 49 | .click | 977,686 | 0.23% | bulksearch.domains | 2,535 | 3 | 2,512 |
| 50 | .tr | 919,678 | 0.22% | bulksearch.domains | 965 | 0 | 965 |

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
