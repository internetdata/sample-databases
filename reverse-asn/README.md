# Reverse ASN

Every AS whose addresses registered domains resolve to, with how many domains there are and up to 1,000 of them, the most popular first, one AS per row.

| Field | Value |
| --- | --- |
| ID | `reverse_asn_v1` |
| Formats | `csvgz` |
| Update frequency | Weekly |
| Full database | 53,474 entries, 37.6 MB as CSV, on 2026-12-27 |
| This sample | 100 rows from the 2026-12-27 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Reverse+ASN+Database+evaluation&products=Reverse+ASN+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-asn) |
| Docs | [docs.internetdata.io/database/reverse-asn](https://docs.internetdata.io/database/reverse-asn?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-asn) |

## Files

- [`reverse_asn_v1.sample.csv`](reverse_asn_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`reverse_asn_v1.sample.csv.gz`](reverse_asn_v1.sample.csv.gz): the same rows gzipped, as the full database ships

## Overview

Reverse ASN lists the domains on every AS whose addresses registered domains resolve to, one row per AS. `total` counts the domains on the addresses the AS announces, each once however many of its addresses it is on: every registered domain whose own A or AAAA record, or its `www` host's, points into the AS's space, following any CNAME. `domains` lists them in one comma-separated field, the most popular first: all of them where there are 1,000 or fewer, and the 1,000 most popular where there are more.

An address counts for the AS [IP ASN](https://docs.internetdata.io/database/ip-asn?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-asn) gives it, the origin of the most specific prefix announcing it. Addresses in no announced range are left out.

The domains and their order are [Reverse IP](https://docs.internetdata.io/database/reverse-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-asn)'s own, grouped by AS, and [Reverse IP Range](https://docs.internetdata.io/database/reverse-ip-range?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-asn) has them by each range an AS announces. For a host, a CDN or a cloud, its domains are its customers' sites; for an enterprise network, they are usually the company's own.

That makes it a measure of hosting market share: `total` ranks hosts, CDNs and clouds by the sites they carry, and `domains` shows which sites those are, a competitor's included.

Reverse ASN was named ASN Hosted Domains until December 2, 2026. Its old ID, `asn_hosted_domains_v1`, still downloads this file, so a script or a delivery that names it keeps working.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `asn` | `integer` | The Autonomous System Number. | `1` |
| `total` | `integer` | How many registered domains resolve to an address the AS announces, through their own A or AAAA record or their www host's, each counted once. | `1` |
| `domains` | `string` | Those domains, comma-separated, the most popular first: all of them, or the 1,000 most popular where there are more. Lowercase, internationalized names in punycode (xn--). | `teknet.net.br` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Reverse+ASN+Database+evaluation&products=Reverse+ASN+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-asn) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=reverse_asn_v1&format=csvgz" \
  -o "reverse_asn_v1.csv.gz.new" && mv "reverse_asn_v1.csv.gz.new" "reverse_asn_v1.csv.gz"
```

Today's sample is on [its page](https://internetdata.io/databases/reverse-asn?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-asn), cut from the latest build.

Back to [all InternetData sample databases](../).
