# Newly Registered Domains

Every domain added to the generic top-level domains in the last 30 days, updated daily, with the day it was added, the day it was removed if it was, the last day it was listed before, its nameservers and its IPv4 addresses, one row each time a domain is added.

| Field | Value |
| --- | --- |
| ID | `newly_registered_domains_v1` |
| Formats | `csvgz` |
| Update frequency | Daily |
| Full database | 11,969,475 entries, 177 MB as CSV, on 2026-12-30 |
| This sample | 100 rows from the 2026-12-30 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Newly+Registered+Domains+Database+evaluation&products=Newly+Registered+Domains+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=newly-registered-domains) |
| Docs | [docs.internetdata.io/database/newly-registered-domains](https://docs.internetdata.io/database/newly-registered-domains?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=newly-registered-domains) |

## Files

- [`newly_registered_domains_v1.sample.csv`](newly_registered_domains_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`newly_registered_domains_v1.sample.csv.gz`](newly_registered_domains_v1.sample.csv.gz): the same rows gzipped, as the full database ships

## Overview

Every domain added to a generic top-level domain in the last 30 days, one row each time it's added: .com, .net and .org, and over a thousand newer ones such as .top, .xyz and .shop. The file is rebuilt daily and sorted newest first, so to take one day's new domains, filter on `added`. Each row carries the day the domain was added, the day it was removed if it was, the last day it was listed before, its nameservers and the IPv4 addresses it resolves to.

Names are lowercase, one label under their TLD, or two under .name. Internationalized names are in their ASCII (punycode) form, `xn--` followed by the encoding.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `domain` | `string` | The registered domain, lowercase, internationalized names in punycode (xn--). | `0-v-0.net` |
| `tld` | `string` | Its generic top-level domain, lowercase, punycode for an internationalized one. | `net` |
| `added` | `date` | The UTC day our daily copy of its zone file first listed it, this time. For a new name, the day it was registered or the next. | `2026-12-30` |
| `removed` | `date` | The first day our daily copy of its zone file no longer listed it: deleted, or suspended on a registry hold, as a takedown is. Empty while it is listed. | `2026-12-30` |
| `prev_seen` | `date` | The newest day a zone file listed it before this return: a dropped name registered again, or one back from a hold. Empty for a name no zone file listed since 2026-01-15. | `2026-11-16` |
| `ns` | `string` | Its nameservers on the day it was added, pipe-separated, sorted, lowercase. | `nick.ns.cloudflare.com\|thea.ns.cloudflar...` |
| `a` | `string` | The IPv4 addresses its apex resolves to, following any CNAME, pipe-separated, from our newest answer. Empty until it is asked, or when it has none. | `104.21.95.30\|172.67.142.161` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Newly+Registered+Domains+Database+evaluation&products=Newly+Registered+Domains+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=newly-registered-domains) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=newly_registered_domains_v1&format=csvgz" \
  -o "newly_registered_domains_v1.csv.gz.new" && mv "newly_registered_domains_v1.csv.gz.new" "newly_registered_domains_v1.csv.gz"
```

Today's sample is on [its page](https://internetdata.io/databases/newly-registered-domains?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=newly-registered-domains), cut from the latest build.

Back to [all InternetData sample databases](../).
