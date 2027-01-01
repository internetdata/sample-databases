# Hosting IP

IPs owned and operated by hosting and cloud providers.

| Field | Value |
| --- | --- |
| ID | `hosting_ip_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 464,634 entries, 3.23 MB as CSV and 5.95 MB as MMDB, on 2027-01-01 |
| This sample | 100 rows from the 2027-01-01 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Hosting+IP+Database+evaluation&products=Hosting+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip) |
| Docs | [docs.internetdata.io/database/hosting-ip/hosting-ip](https://docs.internetdata.io/database/hosting-ip/hosting-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip) |

## Files

- [`hosting_ip_v1.sample.csv`](hosting_ip_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`hosting_ip_v1.sample.csv.gz`](hosting_ip_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`hosting_ip_v1.sample.mmdb`](hosting_ip_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Hosting IP has the ranges that belong to hosting, cloud and datacenter providers. In general people browse from a home, an office or a phone, so a sign-up or a login from one of these ranges is worth a closer look. It doesn't mean a bot by itself, since VPN exits, proxies and crawlers sit there alongside ordinary servers.

`provider` is the company's ID where one is known, and [Hosting Provider](https://docs.internetdata.io/database/hosting-ip/hosting-provider?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip) gives its name and whether it sells cloud, VPS, dedicated, colocation or bulletproof hosting. `confidence` is how sure we are that the range is hosting space, `medium` being less sure than `high`. To let known crawlers through first, check [Bot IP](https://docs.internetdata.io/database/bot-ip/bot-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip).

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `start_ip` | `ipaddress` | Start IP of the IP range. | `1.0.0.0` |
| `end_ip` | `ipaddress` | End IP of the IP range. | `1.0.0.255` |
| `provider` | `string` | Hosting provider's unique ID. | `aspnix` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `medium` |
| `last_seen` | `date` | Last time this observation was made. | `2026-12-31` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | Hosting provider's unique ID. | `aspnix` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `medium` |
| `last_seen` | `date` | Last time this observation was made. | `2026-12-31` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Hosting+IP+Database+evaluation&products=Hosting+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=hosting_ip_v1&format=csvgz" \
  -o "hosting_ip_v1.csv.gz.new" && mv "hosting_ip_v1.csv.gz.new" "hosting_ip_v1.csv.gz"
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=hosting_ip_v1&format=mmdb" \
  -o "hosting_ip_v1.mmdb.new" && mv "hosting_ip_v1.mmdb.new" "hosting_ip_v1.mmdb"
```

Today's sample is on [its page](https://internetdata.io/databases/hosting-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip), cut from the latest build.

Back to [all InternetData sample databases](../).
