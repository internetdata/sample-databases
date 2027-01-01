# Reverse MX

Every mail server registered domains name in their own MX records, with how many domains there are and up to 1,000 of them, the most popular first, one mail server per row.

| Field | Value |
| --- | --- |
| ID | `reverse_mx_v1` |
| Formats | `csvgz` |
| Update frequency | Weekly |
| Full database | 52,082,248 entries, 535 MB as CSV, on 2026-12-27 |
| This sample | 100 rows from the 2026-12-27 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Reverse+MX+Database+evaluation&products=Reverse+MX+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-mx) |
| Docs | [docs.internetdata.io/database/reverse-mx](https://docs.internetdata.io/database/reverse-mx?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-mx) |

## Files

- [`reverse_mx_v1.sample.csv`](reverse_mx_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`reverse_mx_v1.sample.csv.gz`](reverse_mx_v1.sample.csv.gz): the same rows gzipped, as the full database ships

## Overview

Reverse MX is a reverse MX lookup of every mail server that registered domains name in their own MX records, one row per mail server. `total` counts the domains that name it, each once. `domains` lists them in one comma-separated field, the most popular first: all of them where there are 1,000 or fewer, and the 1,000 most popular where there are more.

The domains are those in [Domain List](https://docs.internetdata.io/database/domain-list?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-mx): every one registered under the generic top-level domains and under .ee, .fr, .nu, .se and .sk, and those in use under the other country codes. A mail server is written as the domains' MX records name it: lowercase, with no trailing dot, and an internationalized name in punycode. A null MX, the record that says a domain takes no mail, names no host, so it has no row.

Nearly every mail server serves a single domain: the domain's own mail host, such as `mail.example.com`, or a host its provider gives that one customer. The servers of the shared mail providers are the few rows that carry the rest, up to millions of domains each, so read `total` before you treat the domains on a mail server as related.

To find the domains that share a domain's mail servers, look up its MX records in [Domain DNS MX](https://docs.internetdata.io/database/domain-dns/domain-dns-mx?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-mx), then each mail server's row here. [Reverse NS](https://docs.internetdata.io/database/reverse-ns?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-mx) lists the domains on each nameserver the same way.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `mail_server` | `string` | The mail server's host name, as the domains' own MX records name it. Lowercase, internationalized names in punycode (xn--). | `0--0.ch` |
| `total` | `integer` | How many registered domains name the mail server in their own MX records, each counted once. | `1` |
| `domains` | `string` | Those domains, comma-separated, the most popular first: all of them, or the 1,000 most popular where there are more. Lowercase, internationalized names in punycode (xn--). | `0--0.ch` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Reverse+MX+Database+evaluation&products=Reverse+MX+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-mx) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=reverse_mx_v1&format=csvgz" \
  -o "reverse_mx_v1.csv.gz.new" && mv "reverse_mx_v1.csv.gz.new" "reverse_mx_v1.csv.gz"
```

Today's sample is on [its page](https://internetdata.io/databases/reverse-mx?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=reverse-mx), cut from the latest build.

Back to [all InternetData sample databases](../).
