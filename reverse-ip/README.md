# Reverse IP

Every IP address registered domains resolve to, with how many there are and up to 1,000 of them, the most popular first, one address per row.

| Field | Value |
| --- | --- |
| ID | `reverse_ip_v1` |
| Formats | `csvgz` |
| Update frequency | Weekly |
| Full database | 47,927,213 entries, 2.12 GB as CSV, on 2026-12-27 |
| This sample | 100 rows from the 2026-12-27 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Reverse+IP+Database+evaluation&products=Reverse+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip) |
| Docs | [docs.internetdata.io/database/reverse-ip](https://docs.internetdata.io/database/reverse-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip) |

## Files

- [`reverse_ip_v1.sample.csv`](reverse_ip_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`reverse_ip_v1.sample.csv.gz`](reverse_ip_v1.sample.csv.gz): the same rows gzipped, as the full database ships

## Overview

Reverse IP is a reverse IP lookup of every IPv4 and IPv6 address that registered domains resolve to, one row per address. `total` counts the domains on the address: each registered domain whose own A or AAAA record, or its `www` host's, points there, following any CNAME. `domains` lists them in one comma-separated field, the most popular first: all of them where there are 1,000 or fewer, and the 1,000 most popular where there are more.

The domains are those in Domain List: every one registered under the generic top-level domains and under .ee, .fr, .nu, .se and .sk, and those in use under the other country codes. Subdomains other than `www` don't count, and an address that never appears on the public internet, such as 127.0.0.1, is left out.

A few domains on one address are usually one owner's server. An address with thousands is a hosting platform, a CDN edge or a parking service, where unrelated sites sit side by side, so read `total` before you treat the domains on an address as related. Most addresses hold a single domain.

For a whole network, [Reverse IP Range](https://docs.internetdata.io/database/reverse-ip-range?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip) counts the domains on each announced range and [Reverse ASN](https://docs.internetdata.io/database/reverse-asn?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip) on each AS, each domain once. Adding up this file's rows can't give those counts: a domain on several of a network's addresses would count once for each, and an address lists 1,000 domains at most.

Reverse IP was named IP Hosted Domains until December 2, 2026. Its old ID, `ip_hosted_domains_v1`, still downloads this file, so a script or a delivery that names it keeps working.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | The IP address, IPv4 or IPv6, that the domains resolve to. | `1.0.0.0` |
| `total` | `integer` | How many registered domains resolve to the address, through their own A or AAAA record or their www host's, following any CNAME. | `42` |
| `domains` | `string` | Those domains, comma-separated, the most popular first: all of them, or the 1,000 most popular where there are more. Lowercase, internationalized names in punycode (xn--). | `municipio.gob.pa,mealeysfurniture.com,aa...` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Reverse+IP+Database+evaluation&products=Reverse+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=reverse_ip_v1&format=csvgz" \
  -o "reverse_ip_v1.csv.gz.new" && mv "reverse_ip_v1.csv.gz.new" "reverse_ip_v1.csv.gz"
```

Today's sample is on [its page](https://internetdata.io/databases/reverse-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ip), cut from the latest build.

Back to [all InternetData sample databases](../).
