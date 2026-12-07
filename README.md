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

## 2026-12-06

**423,427,983** registered domain names across 1,432 extensions.
570,376 names were added, 6,362 dropped and 528,649 newly registered that day.

The 50 largest extensions by count (every extension is in the files):

| Rank | Extension | Count | Share | Count from | Added | Dropped | Newly registered |
|---:|---|---:|---:|---|---:|---:|---:|
| 1 | .com | 172,938,956 | 40.84% | registered: [Verisign](https://www.verisign.com/zone-domain-counts/zone_counts.json), 2026-12-07 | 142,885 | 949 | 140,596 |
| 2 | .cn | 20,768,082 | 4.90% | registered: [CNNIC 57th statistical report](https://www.cnnic.cn/n4/2026/0304/c88-11549.html), 2025-12-31 | 71,465 | 113 | 46,396 |
| 3 | .de | 18,466,274 | 4.36% | registered: [DENIC statistics](https://www.denic.de/fileadmin/denic-domainstatistics/denic-domainstatistics-DE_en.csv), 2026-11-30 | 4,461 | 0 | 4,461 |
| 4 | .org | 12,737,569 | 3.01% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/org/org-transactions-202608-en.csv), 2026-08-31 | 7,171 | 38 | 7,050 |
| 5 | .net | 12,722,697 | 3.00% | registered: [Verisign](https://www.verisign.com/zone-domain-counts/zone_counts.json), 2026-12-07 | 7,798 | 113 | 7,657 |
| 6 | .xyz | 12,524,998 | 2.96% | bulksearch.domains | 126,104 | 103 | 126,080 |
| 7 | .uk | 10,849,508 | 2.56% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 6,335 | 1 | 5,494 |
| 8 | .top | 7,186,031 | 1.70% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/top/top-transactions-202608-en.csv), 2026-08-31 | 14,290 | 115 | 14,245 |
| 9 | .nl | 6,266,754 | 1.48% | registered: [SIDN statistics](https://stats.sidnlabs.nl/data/registration-hist.json), 2026-12-06 | 2,208 | 0 | 1,893 |
| 10 | .ru | 6,231,620 | 1.47% | registered: [Coordination Center statistics](https://cctld.ru/), 2026-12-07 | 3,956 | 129 | 3,663 |
| 11 | .br | 6,183,264 | 1.46% | registered: [Registro.br statistics](https://registro.br/nicstats.json), 2026-12-07 | 4,625 | 2 | 3,919 |
| 12 | .info | 5,568,119 | 1.32% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/info/info-transactions-202608-en.csv), 2026-08-31 | 2,920 | 0 | 2,920 |
| 13 | .shop | 4,955,686 | 1.17% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/shop/shop-transactions-202608-en.csv), 2026-08-31 | 12,946 | 5 | 12,946 |
| 14 | .fr | 4,846,081 | 1.14% | registered: [the registry's published list](https://www.afnic.fr/produits-services/services-associes/donnees-partagees/), 2026-12-07 | 3,151 | 1 | 3,138 |
| 15 | .au | 4,430,752 | 1.05% | registered: [auDA Registry Monthly Stats](https://files.auda.org.au/documents/Registry-Monthly-Stats-October-2026.pdf), 2026-10-31 | 1,645 | 36 | 1,644 |
| 16 | .online | 4,096,740 | 0.97% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/online/online-transactions-202608-en.csv), 2026-08-31 | 9,101 | 130 | 9,008 |
| 17 | .in | 4,000,000 | 0.94% | registered: [NIXI](https://nixi.in/), 2026-07-28 | 3,415 | 1 | 3,064 |
| 18 | .ca | 3,734,708 | 0.88% | registered: [CIRA](https://www.cira.ca/en/), 2026-12-06 | 1,935 | 3 | 1,779 |
| 19 | .it | 3,711,201 | 0.88% | registered: [nic.it](https://stats.nic.it/domain/growth), 2026-11-30 | 1,315 | 19 | 1,164 |
| 20 | .eu | 3,699,069 | 0.87% | registered: [EURid statistics](https://api.eurid.eu/statistics/total_registrations/), 2026-12-07 | 1,445 | 0 | 1,445 |
| 21 | .co | 3,450,483 | 0.81% | bulksearch.domains | 4,523 | 17 | 3,644 |
| 22 | .cc | 2,970,691 | 0.70% | bulksearch.domains | 6,128 | 0 | 5,275 |
| 23 | .pl | 2,788,015 | 0.66% | registered: [NASK statistics](https://www.dns.pl/api/stats/adomenypl/day/60), 2026-12-06 | 2,272 | 10 | 2,042 |
| 24 | .ch | 2,700,056 | 0.64% | bulksearch.domains | 1,131 | 3 | 920 |
| 25 | .store | 2,340,256 | 0.55% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/store/store-transactions-202608-en.csv), 2026-08-31 | 4,966 | 249 | 4,933 |
| 26 | .es | 2,277,694 | 0.54% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 1,037 | 0 | 1,037 |
| 27 | .site | 2,216,821 | 0.52% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/site/site-transactions-202608-en.csv), 2026-08-31 | 4,161 | 149 | 4,125 |
| 28 | .vip | 2,067,422 | 0.49% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/vip/vip-transactions-202608-en.csv), 2026-08-31 | 2,689 | 176 | 2,685 |
| 29 | .app | 2,008,867 | 0.47% | bulksearch.domains | 5,638 | 31 | 5,627 |
| 30 | .jp | 1,920,778 | 0.45% | registered: [JPRS statistics](https://jprs.co.jp/en/stat/), 2026-12-01 | 775 | 2 | 653 |
| 31 | .ir | 1,882,443 | 0.44% | registered: [IRNIC statistics](https://api.nic.ir/api/v1/report/domain/), 2026-12-07 | 2,027 | 0 | 2,027 |
| 32 | .us | 1,858,827 | 0.44% | registered: [NTIA usTLD monthly report](https://www.about.us/doc/resources/monthly_reports/year_2026/202607_US_Monthly_Report_July2026_FNL.pdf), 2026-07-31 | 989 | 29 | 909 |
| 33 | .id | 1,770,019 | 0.42% | registered: [PANDI statistics](https://pandi.id/api/v1/domain-statistics/legacy/stats), 2026-12-07 | 4,268 | 1,412 | 2,988 |
| 34 | .be | 1,722,543 | 0.41% | registered: [DNS Belgium statistics](https://www.dnsbelgium.be/api/statistics), 2026-12-07 | 490 | 0 | 490 |
| 35 | .cz | 1,637,530 | 0.39% | registered: [CZ.NIC statistics](https://stats.nic.cz/fred_domains_live_latest?zone=eq.cz), 2026-12-07 | 644 | 0 | 367 |
| 36 | .at | 1,562,179 | 0.37% | registered: [nic.at statistics](https://www.nic.at/de/wissenswertes/statistiken-und-studien), 2026-12-07 | 389 | 0 | 380 |
| 37 | .se | 1,534,838 | 0.36% | registered: [Internetstiftelsen statistics](https://internetstiftelsen.se/registrar-stats/se/activedomains90days.json), 2026-12-07 | 755 | 1 | 745 |
| 38 | .ai | 1,495,203 | 0.35% | bulksearch.domains | 1,860 | 0 | 1,554 |
| 39 | .mx | 1,487,603 | 0.35% | registered: [Registry .MX statistics](https://www.registry.mx/jsf/statistics/statistics_mx.jsf?lng=es), 2026-12-07 | 430 | 1 | 345 |
| 40 | .io | 1,417,971 | 0.33% | bulksearch.domains | 1,165 | 1 | 1,102 |
| 41 | .tr | 1,367,788 | 0.32% | registered: [TRABIS statistics](https://www.trabis.gov.tr/ozet), 2026-12-06 | 1,056 | 0 | 1,056 |
| 42 | .biz | 1,357,344 | 0.32% | bulksearch.domains | 2,003 | 12 | 1,981 |
| 43 | .dk | 1,313,275 | 0.31% | registered: [Punktum dk statistics](https://stats-gateway-service.punktum.dk/api/v1/stats/domain-counts-daily?order=year.asc,month.asc,day_in_month.asc), 2026-12-07 | 302 | 0 | 249 |
| 44 | .za | 1,308,604 | 0.31% | bulksearch.domains | 944 | 0 | 776 |
| 45 | .pro | 1,286,526 | 0.30% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/pro/pro-transactions-202608-en.csv), 2026-08-31 | 1,667 | 0 | 1,667 |
| 46 | .sbs | 1,226,423 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/sbs/sbs-transactions-202608-en.csv), 2026-08-31 | 1,742 | 40 | 1,739 |
| 47 | .bond | 1,214,320 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/bond/bond-transactions-202608-en.csv), 2026-08-31 | 550 | 3 | 549 |
| 48 | .lol | 1,211,169 | 0.29% | bulksearch.domains | 3,218 | 17 | 3,215 |
| 49 | .me | 1,208,814 | 0.29% | bulksearch.domains | 1,025 | 2 | 901 |
| 50 | .kr | 1,137,825 | 0.27% | registered: [KISA statistics](https://krnic.kisa.or.kr/jsp/statboard/domain/reg/currentNation.jsp), 2026-12-06 | 1,056 | 9 | 962 |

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
