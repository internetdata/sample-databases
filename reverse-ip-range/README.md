# Reverse IP Range

Every announced IP range registered domains resolve to, with its AS, how many domains there are and up to 1,000 of them, the most popular first, one range per row.

| Field | Value |
| --- | --- |
| ID | `reverse_ip_range_v1` |
| Formats | `csvgz` |
| Update frequency | Weekly |
| Full database | 400,001 entries, 200 MB as CSV, on 2026-12-27 |
| This sample | 100 rows from the 2026-12-27 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Reverse+IP+Range+Database+evaluation&products=Reverse+IP+Range+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip-range) |
| Docs | [docs.internetdata.io/database/reverse-ip-range](https://docs.internetdata.io/database/reverse-ip-range?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip-range) |

## Files

- [`reverse_ip_range_v1.sample.csv`](reverse_ip_range_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`reverse_ip_range_v1.sample.csv.gz`](reverse_ip_range_v1.sample.csv.gz): the same rows gzipped, as the full database ships

## Overview

Reverse IP Range lists the domains on every announced IPv4 and IPv6 range that registered domains resolve to, one row per range, with the AS that announces it. `total` counts the domains on the range's addresses, each once however many of its addresses it is on: every registered domain whose own A or AAAA record, or its `www` host's, points into the range, following any CNAME. `domains` lists them in one comma-separated field, the most popular first: all of them where there are 1,000 or fewer, and the 1,000 most popular where there are more.

A range is the one [IP ASN](https://docs.internetdata.io/database/ip-asn?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip-range) gives an address: the most specific prefix announcing it, with its origin AS. A range holds none of the addresses of a more specific prefix inside it, which is a row of its own. Addresses in no announced range are left out.

The domains and their order are [Reverse IP](https://docs.internetdata.io/database/reverse-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip-range)'s own, grouped by range: a range carrying thousands is usually a hosting platform, a CDN or a parking service, where unrelated sites sit side by side. [Reverse ASN](https://docs.internetdata.io/database/reverse-asn?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip-range) groups the same domains by AS.

Teams read it to judge a range before they block, allow or report it, and filter on `asn` to rank the ranges a host or a cloud announces by the sites on them.

Reverse IP Range was named Range Hosted Domains until December 2, 2026. Its old ID, `range_hosted_domains_v1`, still downloads this file, so a script or a delivery that names it keeps working.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `prefix` | `string` | An announced IPv4 or IPv6 prefix, as a CIDR. | `1.0.0.0/24` |
| `asn` | `integer` | The Autonomous System Number announcing the prefix. | `13335` |
| `total` | `integer` | How many registered domains resolve to an address in the prefix, through their own A or AAAA record or their www host's, each counted once. | `163` |
| `domains` | `string` | Those domains, comma-separated, the most popular first: all of them, or the 1,000 most popular where there are more. Lowercase, internationalized names in punycode (xn--). | `municipio.gob.pa,mealeysfurniture.com,gm...` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Reverse+IP+Range+Database+evaluation&products=Reverse+IP+Range+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip-range) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=reverse_ip_range_v1&format=csvgz" \
  -o "reverse_ip_range_v1.csv.gz.new" && mv "reverse_ip_range_v1.csv.gz.new" "reverse_ip_range_v1.csv.gz"
```

Today's sample is on [its page](https://internetdata.io/databases/reverse-ip-range?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip-range), cut from the latest build.

Back to [all InternetData sample databases](../).
