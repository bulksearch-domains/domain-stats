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

## 2026-12-05

**423,066,265** registered domain names across 1,432 extensions.
2,659,441 names were added, 10,327 dropped and 963,029 newly registered that day.

The 50 largest extensions by count (every extension is in the files):

| Rank | Extension | Count | Share | Count from | Added | Dropped | Newly registered |
|---:|---|---:|---:|---|---:|---:|---:|
| 1 | .com | 172,913,918 | 40.87% | registered: [Verisign](https://www.verisign.com/zone-domain-counts/zone_counts.json), 2026-12-06 | 126,747 | 5,030 | 120,127 |
| 2 | .cn | 20,768,082 | 4.91% | registered: CNNIC 57th statistical report, 2025-12-31 | 843,168 | 172 | 38,567 |
| 3 | .de | 18,466,274 | 4.36% | registered: [DENIC statistics](https://www.denic.de/fileadmin/denic-domainstatistics/denic-domainstatistics-DE_en.csv), 2026-11-30 | 105,549 | 0 | 105,542 |
| 4 | .org | 12,737,569 | 3.01% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/org/org-transactions-202608-en.csv), 2026-08-31 | 6,793 | 116 | 6,619 |
| 5 | .net | 12,722,550 | 3.01% | registered: [Verisign](https://www.verisign.com/zone-domain-counts/zone_counts.json), 2026-12-06 | 8,861 | 856 | 7,925 |
| 6 | .xyz | 12,398,987 | 2.93% | bulksearch.domains | 140,611 | 243 | 140,474 |
| 7 | .uk | 10,849,508 | 2.56% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 91,026 | 86 | 6,035 |
| 8 | .top | 7,186,031 | 1.70% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/top/top-transactions-202608-en.csv), 2026-08-31 | 11,761 | 241 | 11,561 |
| 9 | .nl | 6,265,576 | 1.48% | registered: [SIDN statistics](https://stats.sidnlabs.nl/data/registration-hist.json), 2026-12-05 | 39,147 | 2 | 2,586 |
| 10 | .ru | 6,227,296 | 1.47% | registered: [Coordination Center statistics](https://cctld.ru/), 2026-12-06 | 108,445 | 0 | 4,577 |
| 11 | .br | 6,178,008 | 1.46% | registered: [Registro.br statistics](https://registro.br/nicstats.json), 2026-12-06 | 181,791 | 10 | 5,964 |
| 12 | .info | 5,568,119 | 1.32% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/info/info-transactions-202608-en.csv), 2026-08-31 | 2,312 | 0 | 2,300 |
| 13 | .shop | 4,955,686 | 1.17% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/shop/shop-transactions-202608-en.csv), 2026-08-31 | 8,624 | 20 | 8,618 |
| 14 | .fr | 4,843,300 | 1.14% | registered: [the registry's published list](https://www.afnic.fr/produits-services/services-associes/donnees-partagees/), 2026-12-06 | 22,856 | 1 | 2,620 |
| 15 | .au | 4,430,752 | 1.05% | registered: auDA Registry Monthly Stats, 2026-10-31 | 32,736 | 5 | 32,734 |
| 16 | .online | 4,096,740 | 0.97% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/online/online-transactions-202608-en.csv), 2026-08-31 | 8,479 | 101 | 8,352 |
| 17 | .in | 3,900,000 | 0.92% | registered: NIXI, 2026-06-30 | 36,722 | 1 | 3,475 |
| 18 | .ca | 3,734,708 | 0.88% | registered: CIRA, 2026-12-06 | 29,397 | 0 | 1,791 |
| 19 | .eu | 3,699,064 | 0.87% | registered: [EURid statistics](https://api.eurid.eu/statistics/total_registrations/), 2026-12-06 | 20,886 | 1 | 20,886 |
| 20 | .it | 3,681,717 | 0.87% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 21,220 | 7 | 1,540 |
| 21 | .co | 3,445,977 | 0.81% | bulksearch.domains | 38,357 | 3 | 37,861 |
| 22 | .cc | 2,964,562 | 0.70% | bulksearch.domains | 103,255 | 1 | 87,312 |
| 23 | .pl | 2,787,660 | 0.66% | registered: [NASK statistics](https://www.dns.pl/api/stats/adomenypl/day/60), 2026-12-05 | 35,075 | 8 | 27,974 |
| 24 | .ch | 2,699,128 | 0.64% | registered: [SWITCH statistics](https://www.nic.ch/statistics-data/domains_ch_monthly.csv), 2026-11-15 | 989 | 7 | 785 |
| 25 | .store | 2,340,256 | 0.55% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/store/store-transactions-202608-en.csv), 2026-08-31 | 3,901 | 41 | 3,859 |
| 26 | .es | 2,277,694 | 0.54% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 24,344 | 0 | 24,344 |
| 27 | .site | 2,216,821 | 0.52% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/site/site-transactions-202608-en.csv), 2026-08-31 | 3,870 | 56 | 3,820 |
| 28 | .vip | 2,067,422 | 0.49% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/vip/vip-transactions-202608-en.csv), 2026-08-31 | 2,917 | 473 | 2,530 |
| 29 | .app | 2,003,257 | 0.47% | bulksearch.domains | 5,523 | 14 | 5,503 |
| 30 | .jp | 1,920,778 | 0.45% | registered: [JPRS statistics](https://jprs.co.jp/en/stat/), 2026-12-01 | 12,698 | 1 | 1,087 |
| 31 | .ir | 1,884,108 | 0.45% | registered: [IRNIC statistics](https://api.nic.ir/api/v1/report/domain/), 2026-12-06 | 33,395 | 1,676 | 33,395 |
| 32 | .us | 1,858,827 | 0.44% | registered: NTIA usTLD monthly report, 2026-07-31 | 9,186 | 67 | 917 |
| 33 | .id | 1,767,573 | 0.42% | registered: [PANDI statistics](https://pandi.id/api/v1/domain-statistics/legacy/stats), 2026-12-06 | 68,133 | 0 | 2,264 |
| 34 | .be | 1,722,115 | 0.41% | registered: [DNS Belgium statistics](https://www.dnsbelgium.be/api/statistics), 2026-12-06 | 14,536 | 0 | 14,536 |
| 35 | .cz | 1,637,184 | 0.39% | registered: [CZ.NIC statistics](https://stats.nic.cz/fred_domains_live_latest?zone=eq.cz), 2026-12-06 | 11,290 | 5 | 639 |
| 36 | .at | 1,562,178 | 0.37% | registered: [nic.at statistics](https://www.nic.at/de/wissenswertes/statistiken-und-studien), 2026-12-06 | 14,947 | 0 | 14,653 |
| 37 | .se | 1,534,573 | 0.36% | registered: [Internetstiftelsen statistics](https://internetstiftelsen.se/registrar-stats/se/activedomains90days.json), 2026-12-06 | 896 | 0 | 504 |
| 38 | .ai | 1,493,342 | 0.35% | bulksearch.domains | 10,796 | 0 | 1,451 |
| 39 | .mx | 1,487,703 | 0.35% | registered: [Registry .MX statistics](https://www.registry.mx/jsf/statistics/statistics_mx.jsf?lng=es), 2026-12-06 | 11,960 | 1 | 476 |
| 40 | .io | 1,416,807 | 0.33% | bulksearch.domains | 7,564 | 0 | 7,260 |
| 41 | .tr | 1,372,546 | 0.32% | registered: [TRABIS statistics](https://www.trabis.gov.tr/ozet), 2026-12-05 | 14,822 | 0 | 14,822 |
| 42 | .biz | 1,355,353 | 0.32% | bulksearch.domains | 2,846 | 12 | 2,832 |
| 43 | .dk | 1,313,123 | 0.31% | registered: [Punktum dk statistics](https://stats-gateway-service.punktum.dk/api/v1/stats/domain-counts-daily?order=year.asc,month.asc,day_in_month.asc), 2026-12-06 | 5,909 | 1 | 372 |
| 44 | .za | 1,307,659 | 0.31% | bulksearch.domains | 14,687 | 0 | 14,584 |
| 45 | .pro | 1,286,526 | 0.30% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/pro/pro-transactions-202608-en.csv), 2026-08-31 | 878 | 0 | 868 |
| 46 | .sbs | 1,226,423 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/sbs/sbs-transactions-202608-en.csv), 2026-08-31 | 819 | 11 | 802 |
| 47 | .bond | 1,214,320 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/bond/bond-transactions-202608-en.csv), 2026-08-31 | 429 | 2 | 424 |
| 48 | .lol | 1,207,965 | 0.29% | bulksearch.domains | 929 | 52 | 903 |
| 49 | .me | 1,207,791 | 0.29% | bulksearch.domains | 8,087 | 0 | 7,842 |
| 50 | .kr | 1,137,825 | 0.27% | registered: [KISA statistics](https://krnic.kisa.or.kr/jsp/statboard/domain/reg/currentNation.jsp), 2026-12-06 | 15,233 | 8 | 959 |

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
