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

## 2027-01-01

**429,612,021** registered domain names across 1,432 extensions.
557,139 names were added, 265,724 dropped and 435,888 newly registered that day.

The 50 largest extensions by count (every extension is in the files):

| Rank | Extension | Count | Share | Count from | Added | Dropped | Newly registered |
|---:|---|---:|---:|---|---:|---:|---:|
| 1 | .com | 174,282,180 | 40.57% | registered: [Verisign](https://www.verisign.com/zone-domain-counts/zone_counts.json), 2027-01-02 | 119,451 | 96,023 | 114,647 |
| 2 | .cn | 20,768,082 | 4.83% | registered: [CNNIC 57th statistical report](https://www.cnnic.cn/n4/2026/0304/c88-11549.html), 2025-12-31 | 37,515 | 14,364 | 22,097 |
| 3 | .de | 18,530,370 | 4.31% | registered: [DENIC statistics](https://www.denic.de/fileadmin/denic-domainstatistics/denic-domainstatistics-DE_en.csv), 2026-12-31 | 16,859 | 4,484 | 16,736 |
| 4 | .xyz | 13,578,322 | 3.16% | bulksearch.domains | 9,615 | 11,129 | 4,725 |
| 5 | .org | 12,800,382 | 2.98% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/org/org-transactions-202609-en.csv), 2026-09-30 | 6,806 | 1,872 | 6,401 |
| 6 | .net | 12,752,936 | 2.97% | registered: [Verisign](https://www.verisign.com/zone-domain-counts/zone_counts.json), 2027-01-02 | 6,844 | 6,124 | 6,550 |
| 7 | .uk | 10,961,001 | 2.55% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-12-01 | 11,427 | 10 | 7,355 |
| 8 | .top | 7,216,779 | 1.68% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/top/top-transactions-202609-en.csv), 2026-09-30 | 10,964 | 13,910 | 10,781 |
| 9 | .nl | 6,291,184 | 1.46% | registered: [SIDN statistics](https://stats.sidnlabs.nl/data/registration-hist.json), 2026-12-31 | 7,854 | 1,418 | 2,969 |
| 10 | .br | 6,257,198 | 1.46% | registered: [Registro.br statistics](https://registro.br/nicstats.json), 2027-01-01 | 4,552 | 10 | 4,065 |
| 11 | .ru | 6,224,143 | 1.45% | registered: [Coordination Center statistics](https://cctld.ru/), 2027-01-01 | 4,699 | 2,617 | 3,076 |
| 12 | .info | 5,539,464 | 1.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/info/info-transactions-202609-en.csv), 2026-09-30 | 2,508 | 6,980 | 2,406 |
| 13 | .shop | 4,976,121 | 1.16% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/shop/shop-transactions-202609-en.csv), 2026-09-30 | 7,202 | 36,862 | 7,063 |
| 14 | .fr | 4,919,858 | 1.15% | registered: [the registry's published list](https://www.afnic.fr/produits-services/services-associes/donnees-partagees/), 2027-01-02 | 3,445 | 1 | 3,429 |
| 15 | .au | 4,452,780 | 1.04% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-11-01 | 4,686 | 22,104 | 4,208 |
| 16 | .online | 4,184,968 | 0.97% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/online/online-transactions-202609-en.csv), 2026-09-30 | 6,127 | 3,074 | 5,918 |
| 17 | .in | 4,000,000 | 0.93% | registered: [NIXI](https://nixi.in/), 2026-07-28 | 4,947 | 465 | 3,963 |
| 18 | .ca | 3,734,708 | 0.87% | registered: [CIRA](https://www.cira.ca/en/), 2026-12-06 | 5,622 | 80 | 2,638 |
| 19 | .it | 3,711,933 | 0.86% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-12-01 | 4,679 | 889 | 1,578 |
| 20 | .eu | 3,709,624 | 0.86% | registered: [EURid statistics](https://api.eurid.eu/statistics/total_registrations/), 2027-01-01 | 13,158 | 0 | 13,113 |
| 21 | .co | 3,560,766 | 0.83% | bulksearch.domains | 8,956 | 500 | 3,243 |
| 22 | .cc | 3,097,066 | 0.72% | bulksearch.domains | 12,250 | 5,400 | 6,949 |
| 23 | .pl | 2,818,209 | 0.66% | active: [NASK zone statistics](https://www.dns.pl/api/zone-stats), 2027-01-01 | 4,297 | 8 | 2,058 |
| 24 | .ch | 2,722,267 | 0.63% | bulksearch.domains | 1,057 | 629 | 866 |
| 25 | .store | 2,344,151 | 0.55% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/store/store-transactions-202609-en.csv), 2026-09-30 | 3,363 | 2,468 | 3,253 |
| 26 | .es | 2,295,424 | 0.53% | registered: [CENTR](https://stats.centr.org/datatable/download/47?file=--.csv&format=csv&sort_column=registered&sort_direction=desc), 2026-12-01 | 4,150 | 0 | 4,145 |
| 27 | .site | 2,273,531 | 0.53% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/site/site-transactions-202609-en.csv), 2026-09-30 | 3,488 | 3,466 | 3,243 |
| 28 | .app | 2,144,137 | 0.50% | bulksearch.domains | 5,661 | 479 | 5,593 |
| 29 | .vip | 2,096,159 | 0.49% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/vip/vip-transactions-202609-en.csv), 2026-09-30 | 2,027 | 2,026 | 1,937 |
| 30 | .jp | 1,936,792 | 0.45% | registered: [JPRS statistics](https://jprs.co.jp/en/stat/data/jpdomain_stats.cvs), 2027-01-01 | 3,280 | 1 | 427 |
| 31 | .ir | 1,908,756 | 0.44% | registered: [IRNIC statistics](https://api.nic.ir/api/v1/report/domain/), 2027-01-02 | 10,911 | 1 | 10,908 |
| 32 | .id | 1,862,351 | 0.43% | registered: [PANDI statistics](https://pandi.id/api/v1/domain-statistics/legacy/stats), 2027-01-01 | 5,327 | 429 | 3,384 |
| 33 | .us | 1,858,827 | 0.43% | registered: [NTIA usTLD monthly report](https://www.about.us/doc/resources/monthly_reports/year_2026/202607_US_Monthly_Report_July2026_FNL.pdf), 2026-07-31 | 2,628 | 481 | 1,013 |
| 34 | .be | 1,728,168 | 0.40% | registered: [DNS Belgium statistics](https://www.dnsbelgium.be/api/statistics), 2027-01-01 | 2,673 | 0 | 482 |
| 35 | .cz | 1,647,034 | 0.38% | registered: [CZ.NIC statistics](https://stats.nic.cz/fred_domains_live_latest?zone=eq.cz), 2027-01-01 | 1,777 | 0 | 667 |
| 36 | .at | 1,567,812 | 0.36% | registered: [nic.at statistics](https://www.nic.at/de/wissenswertes/statistiken-und-studien), 2027-01-01 | 2,049 | 184 | 361 |
| 37 | .se | 1,541,826 | 0.36% | registered: [Internetstiftelsen statistics](https://internetstiftelsen.se/registrar-stats/se/activedomains90days.json), 2027-01-01 | 777 | 7 | 737 |
| 38 | .ai | 1,530,668 | 0.36% | bulksearch.domains | 2,141 | 817 | 1,459 |
| 39 | .mx | 1,495,457 | 0.35% | registered: [Registry .MX statistics](https://www.registry.mx/jsf/statistics/statistics_mx.jsf?lng=es), 2027-01-02 | 1,412 | 3 | 336 |
| 40 | .lol | 1,477,444 | 0.34% | bulksearch.domains | 8,650 | 104 | 8,500 |
| 41 | .io | 1,446,058 | 0.34% | bulksearch.domains | 1,667 | 1,065 | 1,160 |
| 42 | .tr | 1,386,915 | 0.32% | registered: [TRABIS statistics](https://www.trabis.gov.tr/ozet), 2026-12-31 | 4,687 | 2 | 927 |
| 43 | .biz | 1,355,904 | 0.32% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/biz/biz-transactions-202609-en.csv), 2026-09-30 | 322 | 711 | 241 |
| 44 | .za | 1,328,549 | 0.31% | bulksearch.domains | 624 | 1 | 485 |
| 45 | .dk | 1,320,425 | 0.31% | registered: [Punktum dk statistics](https://stats-gateway-service.punktum.dk/api/v1/stats/domain-counts-daily?order=year.asc,month.asc,day_in_month.asc), 2027-01-01 | 1,432 | 132 | 362 |
| 46 | .bond | 1,277,769 | 0.30% | bulksearch.domains | 861 | 104 | 713 |
| 47 | .pro | 1,256,891 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/pro/pro-transactions-202609-en.csv), 2026-09-30 | 1,140 | 988 | 1,062 |
| 48 | .me | 1,227,786 | 0.29% | bulksearch.domains | 3,119 | 3,157 | 1,330 |
| 49 | .sbs | 1,224,693 | 0.29% | registered: [ICANN monthly registry report](https://www.icann.org/sites/default/files/mrr/sbs/sbs-transactions-202609-en.csv), 2026-09-30 | 635 | 434 | 599 |
| 50 | .kr | 1,137,825 | 0.26% | registered: [KISA statistics](https://krnic.kisa.or.kr/jsp/statboard/domain/reg/currentNation.jsp), 2026-12-06 | 3,282 | 14 | 684 |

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
