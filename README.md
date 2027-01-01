# Domain statistics from bulksearch.domains

How many domain names are registered under every extension (TLD), updated every day by
[bulksearch.domains](https://bulksearch.domains). 1,432 extensions, from `.com` to the smallest
country codes and brand TLDs, in two CSV files:

- [`domain-stats.csv`](domain-stats.csv): one line per extension, `tld,count`.
- [`domain-stats-detailed.csv`](domain-stats-detailed.csv): the count with what it rests on: the
  newest published registered and active figures with their source, link and date, our own counts,
  coverage, and the day's added, dropped and newly registered names.

Both files keep the same name and are replaced every day; the history is the git history (one
commit per day). Free to use under [CC BY 4.0](LICENSE), with credit and a link to
https://bulksearch.domains (see [Licence](#licence)).

## 2026-12-31

**429,357,927** registered domain names across 1,432 extensions.
436,484 names were added, 318,129 dropped and 400,884 newly registered that day.

The 50 largest extensions by count (every extension is in the files):

| Rank | Extension | Count | Share | Count from | Added | Dropped | Newly registered |
|---:|---|---:|---:|---|---:|---:|---:|
| 1 | .com | 174,261,959 | 40.59% | registered: [Verisign](https://www.verisign.com/zone-domain-counts/zone_counts.json), 2027-01-01 | 124,443 | 101,308 | 120,621 |
| 2 | .cn | 20,768,082 | 4.84% | registered: [CNNIC 57th statistical report](https://www.cnnic.cn/n4/2026/0304/c88-11549.html), 2025-12-31 | 37,055 | 12,293 | 29,434 |
| 3 | .de | 18,466,274 | 4.30% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-12-01 | 3,498 | 7,162 | 3,429 |
| 4 | .xyz | 13,579,842 | 3.16% | bulksearch.domains | 14,991 | 35,596 | 4,982 |
| 5 | .org | 12,800,382 | 2.98% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/org/org-transactions-202609-en.csv), 2026-09-30 | 7,298 | 6,217 | 6,904 |
| 6 | .net | 12,754,586 | 2.97% | registered: [Verisign](https://www.verisign.com/zone-domain-counts/zone_counts.json), 2027-01-01 | 7,108 | 3,339 | 6,767 |
| 7 | .uk | 10,961,001 | 2.55% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-12-01 | 6,245 | 19 | 5,843 |
| 8 | .top | 7,216,779 | 1.68% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/top/top-transactions-202609-en.csv), 2026-09-30 | 13,230 | 17,153 | 12,919 |
| 9 | .nl | 6,291,621 | 1.47% | registered: [SIDN statistics](https://stats.sidnlabs.nl/data/registration-hist.json), 2026-12-30 | 1,712 | 1,077 | 1,479 |
| 10 | .br | 6,257,336 | 1.46% | registered: [Registro.br statistics](https://registro.br/nicstats.json), 2026-12-31 | 3,582 | 5 | 3,060 |
| 11 | .ru | 6,220,914 | 1.45% | registered: [Coordination Center statistics](https://cctld.ru/), 2026-12-31 | 2,723 | 2 | 2,420 |
| 12 | .info | 5,539,464 | 1.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/info/info-transactions-202609-en.csv), 2026-09-30 | 2,521 | 24,131 | 2,405 |
| 13 | .shop | 4,976,121 | 1.16% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/shop/shop-transactions-202609-en.csv), 2026-09-30 | 7,305 | 29,258 | 7,137 |
| 14 | .fr | 4,916,779 | 1.15% | registered: [the registry's published list](https://www.afnic.fr/produits-services/services-associes/donnees-partagees/), 2027-01-01 | 2,910 | 1 | 2,898 |
| 15 | .au | 4,452,780 | 1.04% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,277 | 3 | 1,272 |
| 16 | .online | 4,184,968 | 0.97% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/online/online-transactions-202609-en.csv), 2026-09-30 | 6,170 | 5,095 | 5,845 |
| 17 | .in | 4,000,000 | 0.93% | registered: [NIXI](https://nixi.in/), 2026-07-28 | 3,660 | 2,304 | 3,326 |
| 18 | .ca | 3,734,708 | 0.87% | registered: [CIRA](https://www.cira.ca/en/), 2026-12-06 | 2,246 | 851 | 2,109 |
| 19 | .it | 3,711,933 | 0.86% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-12-01 | 744 | 919 | 677 |
| 20 | .eu | 3,710,258 | 0.86% | registered: [EURid statistics](https://api.eurid.eu/statistics/total_registrations/), 2026-12-31 | 916 | 0 | 914 |
| 21 | .co | 3,552,310 | 0.83% | bulksearch.domains | 3,828 | 1,303 | 2,027 |
| 22 | .cc | 3,090,223 | 0.72% | bulksearch.domains | 6,550 | 3,376 | 6,036 |
| 23 | .pl | 2,817,179 | 0.66% | active: [NASK zone statistics](https://www.dns.pl/api/zone-stats), 2026-12-31 | 1,262 | 1 | 1,074 |
| 24 | .ch | 2,721,839 | 0.63% | bulksearch.domains | 1,099 | 576 | 927 |
| 25 | .store | 2,344,151 | 0.55% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/store/store-transactions-202609-en.csv), 2026-09-30 | 3,668 | 4,142 | 3,426 |
| 26 | .es | 2,295,424 | 0.53% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-12-01 | 680 | 0 | 679 |
| 27 | .site | 2,273,531 | 0.53% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/site/site-transactions-202609-en.csv), 2026-09-30 | 2,965 | 4,427 | 2,656 |
| 28 | .app | 2,138,961 | 0.50% | bulksearch.domains | 5,290 | 2,153 | 5,219 |
| 29 | .vip | 2,096,159 | 0.49% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/vip/vip-transactions-202609-en.csv), 2026-09-30 | 1,911 | 1,796 | 1,734 |
| 30 | .jp | 1,936,792 | 0.45% | registered: [JPRS statistics](https://jprs.co.jp/en/stat/data/jpdomain_stats.cvs), 2027-01-01 | 420 | 2 | 355 |
| 31 | .ir | 1,907,516 | 0.44% | registered: [IRNIC statistics](https://api.nic.ir/api/v1/report/domain/), 2027-01-01 | 1,124 | 0 | 1,123 |
| 32 | .id | 1,860,588 | 0.43% | registered: [PANDI statistics](https://pandi.id/api/v1/domain-statistics/legacy/stats), 2026-12-31 | 3,110 | 342 | 3,005 |
| 33 | .us | 1,858,827 | 0.43% | registered: [NTIA usTLD monthly report](https://www.about.us/doc/resources/monthly_reports/year_2026/202607_US_Monthly_Report_July2026_FNL.pdf), 2026-07-31 | 836 | 650 | 710 |
| 34 | .be | 1,728,935 | 0.40% | registered: [DNS Belgium statistics](https://www.dnsbelgium.be/api/statistics), 2026-12-31 | 433 | 0 | 375 |
| 35 | .cz | 1,646,704 | 0.38% | registered: [CZ.NIC statistics](https://stats.nic.cz/fred_domains_live_latest?zone=eq.cz), 2026-12-31 | 519 | 3 | 406 |
| 36 | .at | 1,567,694 | 0.37% | registered: [nic.at statistics](https://www.nic.at/de/wissenswertes/statistiken-und-studien), 2026-12-31 | 257 | 235 | 203 |
| 37 | .se | 1,541,757 | 0.36% | registered: [Internetstiftelsen statistics](https://internetstiftelsen.se/registrar-stats/se/activedomains90days.json), 2026-12-31 | 530 | 0 | 515 |
| 38 | .ai | 1,529,345 | 0.36% | bulksearch.domains | 1,357 | 41 | 1,230 |
| 39 | .mx | 1,495,577 | 0.35% | registered: [Registry .MX statistics](https://www.registry.mx/jsf/statistics/statistics_mx.jsf?lng=es), 2027-01-01 | 512 | 1,006 | 436 |
| 40 | .lol | 1,468,899 | 0.34% | bulksearch.domains | 14,132 | 648 | 14,070 |
| 41 | .io | 1,445,458 | 0.34% | bulksearch.domains | 988 | 116 | 928 |
| 42 | .tr | 1,385,196 | 0.32% | registered: [TRABIS statistics](https://www.trabis.gov.tr/ozet), 2026-12-30 | 863 | 2 | 712 |
| 43 | .biz | 1,355,904 | 0.32% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/biz/biz-transactions-202609-en.csv), 2026-09-30 | 354 | 636 | 326 |
| 44 | .za | 1,327,927 | 0.31% | bulksearch.domains | 511 | 1 | 390 |
| 45 | .dk | 1,320,847 | 0.31% | registered: [Punktum dk statistics](https://stats-gateway-service.punktum.dk/api/v1/stats/domain-counts-daily?order=year.asc,month.asc,day_in_month.asc), 2026-12-31 | 173 | 263 | 138 |
| 46 | .bond | 1,277,012 | 0.30% | bulksearch.domains | 385 | 6,318 | 381 |
| 47 | .pro | 1,256,891 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/pro/pro-transactions-202609-en.csv), 2026-09-30 | 1,823 | 3,402 | 1,761 |
| 48 | .me | 1,227,826 | 0.29% | bulksearch.domains | 1,648 | 87 | 959 |
| 49 | .sbs | 1,224,693 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/sbs/sbs-transactions-202609-en.csv), 2026-09-30 | 1,157 | 3,440 | 1,144 |
| 50 | .kr | 1,137,825 | 0.27% | registered: [KISA statistics](https://krnic.kisa.or.kr/jsp/statboard/domain/reg/currentNation.jsp), 2026-12-06 | 646 | 12 | 562 |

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

`count` is chosen in this order:

1. **A current published registered figure is the count.** When the newest published registered
   figure is at most **7 days** older than the day (for `.com` and `.net` that is Verisign's daily
   count), `count` is that figure, even when our own count is higher: ours keeps a name for up to
   60 days after it leaves a zone, until the registry confirms that it is gone, so it can run
   slightly above a current registry figure. The one exception is a published active figure that is
   as recent and larger (more names in the zone than the registry reports as registered): then
   `count` is the active figure.
2. **Only when there is no current published registered figure** (the newest is older, like ICANN's
   monthly registry reports, which run about three months behind, or there is none) is `count` the
   largest of the published registered figure, the published active figure and our own registered
   count. An old figure misses the names registered since, the active figure misses the names
   outside the zone, and our own count misses the names we have not found yet, so the largest is the
   closest.

A day's figures are those published up to the end of the day (14:00 UTC of the next date): Verisign's
count stamped at midnight and the next morning's zone files describe the registry at the end of the
day. `count_basis` names the figure used. `coverage_registered` shows how much of the count our own
data holds; it is below 1 only where a current registry figure is above our count.

## How we collect the data

Names enter our data from zone files (ICANN CZDS for every generic TLD that publishes one, zone
transfers where registries allow them), registries' published lists, certificate transparency logs,
our own DNS crawls and several other sources that help discover new names. No source decides on its
own: every name is checked by WHOIS lookups of our own or in the DNS (queries to the extension's
authoritative nameservers), and the registry's WHOIS answer outranks the DNS. A
name that leaves a zone stays registered until the registry confirms that it is gone or 60 days
pass. Every day we measure our own accuracy against WHOIS lookups on samples and against
popular-site lists. More: https://bulksearch.domains/docs/methodology.

## Licence

The data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may copy,
share and adapt it for any purpose, commercial included, provided you give credit to
**bulksearch.domains** with a link to https://bulksearch.domains, and say if you changed it. For
example:

> Domain statistics: [bulksearch.domains](https://bulksearch.domains), CC BY 4.0

Lists of the registered names themselves, WHOIS data and daily changes are available at
https://bulksearch.domains/data.
