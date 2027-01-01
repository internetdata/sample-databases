# CDN IP

IPs operated by content delivery networks.

| Field | Value |
| --- | --- |
| ID | `cdn_ip_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 298,322 entries, 1.83 MB as CSV and 2.12 MB as MMDB, on 2027-01-01 |
| This sample | 100 rows from the 2027-01-01 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=CDN+IP+Database+evaluation&products=CDN+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=cdn-ip) |
| Docs | [docs.internetdata.io/database/cdn-ip/cdn-ip](https://docs.internetdata.io/database/cdn-ip/cdn-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=cdn-ip) |

## Files

- [`cdn_ip_v1.sample.csv`](cdn_ip_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`cdn_ip_v1.sample.csv.gz`](cdn_ip_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`cdn_ip_v1.sample.mmdb`](cdn_ip_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Traffic through a CDN edge arrives from the CDN's address, not the client's, so treating these IPs as residential causes false positives. Use them to allowlist or attribute that traffic.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `start_ip` | `ipaddress` | Start IP of the IP range. | `1.0.0.0` |
| `end_ip` | `ipaddress` | End IP of the IP range. | `1.0.0.0` |
| `provider` | `string` | CDN provider's unique ID. | `cloudflare` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `high` |
| `last_seen` | `date` | Last time this observation was made. | `2027-01-01` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | CDN provider's unique ID. | `cloudflare` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `high` |
| `last_seen` | `date` | Last time this observation was made. | `2027-01-01` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=CDN+IP+Database+evaluation&products=CDN+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=cdn-ip) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=cdn_ip_v1&format=csvgz" \
  -o "cdn_ip_v1.csv.gz.new" && mv "cdn_ip_v1.csv.gz.new" "cdn_ip_v1.csv.gz"
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=cdn_ip_v1&format=mmdb" \
  -o "cdn_ip_v1.mmdb.new" && mv "cdn_ip_v1.mmdb.new" "cdn_ip_v1.mmdb"
```

Today's sample is on [its page](https://internetdata.io/databases/cdn-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=cdn-ip), cut from the latest build.

Back to [all InternetData sample databases](../).
