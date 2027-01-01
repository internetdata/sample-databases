# Domain List

Every active domain under .com, .net, .org, over a thousand other generic top-level domains, .ee, .nu, .se and .sk, and the domains in use under other country codes like .de and .uk. Each row has one domain name.

| Field | Value |
| --- | --- |
| ID | `domain_list_v1` |
| Formats | `csvgz` |
| Update frequency | Weekly |
| Full database | 377,354,436 entries, 1.43 GB as CSV, on 2026-12-29 |
| This sample | 100 rows from the 2026-12-29 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Domain+List+Database+evaluation&products=Domain+List+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=domain-list) |
| Docs | [docs.internetdata.io/database/domain-list](https://docs.internetdata.io/database/domain-list?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=domain-list) |

## Files

- [`domain_list_v1.sample.csv`](domain_list_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`domain_list_v1.sample.csv.gz`](domain_list_v1.sample.csv.gz): the same rows gzipped, as the full database ships

## Overview

Domain List covers every active domain under .com, .net, .org and over a thousand other generic top-level domains, including .top, .xyz and .info. A domain is active when it has nameservers. One that was registered there without any can't be reached and isn't listed, which is why a registry's own count is higher. The database also holds every active domain under four country codes, .ee, .nu, .se and .sk. A newly registered .fr domain can take several weeks to appear. For many other country codes, including .de, .uk, .cn and .br, the file lists registered domains seen in use in the last 90 days. A domain that nobody uses can be missing. One name per row, lowercase, as registered: one label under its TLD, two under .name, which registers `first.last.name`, or one under a country-code second level such as `co.uk` or `pp.se`. Internationalized names are in their ASCII (punycode) form, `xn--` followed by the encoding.

A row is never a subdomain, a nameserver host such as `ns1.example.com`, or a TLD or a registry's second level, such as `com.fj`, on its own.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `domain` | `string` | Fully-qualified domain name. | `0---------------------------------------...` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Domain+List+Database+evaluation&products=Domain+List+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=domain-list) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=domain_list_v1&format=csvgz" \
  -o "domain_list_v1.csv.gz.new" && mv "domain_list_v1.csv.gz.new" "domain_list_v1.csv.gz"
```

Today's sample is on [its page](https://internetdata.io/databases/domain-list?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=domain-list), cut from the latest build.

Back to [all InternetData sample databases](../).
