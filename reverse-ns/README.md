# Reverse NS

Every nameserver registered domains name in their own NS records, with how many domains there are and up to 1,000 of them, the most popular first, one nameserver per row.

| Field | Value |
| --- | --- |
| ID | `reverse_ns_v1` |
| Formats | `csvgz` |
| Update frequency | Weekly |
| Full database | 3,290,531 entries, 404 MB as CSV, on 2026-12-27 |
| This sample | 100 rows from the 2026-12-27 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Reverse+NS+Database+evaluation&products=Reverse+NS+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ns) |
| Docs | [docs.internetdata.io/database/reverse-ns](https://docs.internetdata.io/database/reverse-ns?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ns) |

## Files

- [`reverse_ns_v1.sample.csv`](reverse_ns_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`reverse_ns_v1.sample.csv.gz`](reverse_ns_v1.sample.csv.gz): the same rows gzipped, as the full database ships

## Overview

Reverse NS is a reverse NS lookup of every nameserver that registered domains name in their own NS records, one row per nameserver. `total` counts the domains that name it, each once. `domains` lists them in one comma-separated field, the most popular first: all of them where there are 1,000 or fewer, and the 1,000 most popular where there are more.

The domains are those in [Domain List](https://docs.internetdata.io/database/domain-list?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ns): every one registered under the generic top-level domains and under .ee, .fr, .nu, .se and .sk, and those in use under the other country codes. A nameserver is written as the domains' NS records name it: lowercase, with no trailing dot, and an internationalized name in punycode.

A nameserver with millions of domains belongs to a DNS host, a registrar or a parking service, where unrelated domains sit side by side. One with a few is usually one owner's, often under that owner's own domain, so read `total` before you treat the domains on a nameserver as related. Most nameservers serve a single domain.

To find the domains that share a domain's nameservers, look up its NS records in [Domain DNS NS](https://docs.internetdata.io/database/domain-dns/domain-dns-ns?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ns), then each nameserver's row here. [Reverse MX](https://docs.internetdata.io/database/reverse-mx?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ns) lists the domains on each mail server the same way.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `nameserver` | `string` | The nameserver's host name, as the domains' own NS records name it. Lowercase, internationalized names in punycode (xn--). | `0-have-you-tried-updating-it.patchletter...` |
| `total` | `integer` | How many registered domains name the nameserver in their own NS records, each counted once. | `2` |
| `domains` | `string` | Those domains, comma-separated, the most popular first: all of them, or the 1,000 most popular where there are more. Lowercase, internationalized names in punycode (xn--). | `patchletter.com,patchletter.de` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Reverse+NS+Database+evaluation&products=Reverse+NS+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ns) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=reverse_ns_v1&format=csvgz" \
  -o "reverse_ns_v1.csv.gz.new" && mv "reverse_ns_v1.csv.gz.new" "reverse_ns_v1.csv.gz"
```

Today's sample is on [its page](https://internetdata.io/databases/reverse-ns?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-ns), cut from the latest build.

Back to [all InternetData sample databases](../).
