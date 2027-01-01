# VPN IP

IPs operated as commercial VPN exit infrastructure.

| Field | Value |
| --- | --- |
| ID | `vpn_ip_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 18,999,521 entries, 134 MB as CSV and 178 MB as MMDB, on 2027-01-01 |
| This sample | 100 rows from the 2027-01-01 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=VPN+IP+Database+evaluation&products=VPN+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=vpn-ip) |
| Docs | [docs.internetdata.io/database/vpn-ip/vpn-ip](https://docs.internetdata.io/database/vpn-ip/vpn-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=vpn-ip) |

## Files

- [`vpn_ip_v1.sample.csv`](vpn_ip_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`vpn_ip_v1.sample.csv.gz`](vpn_ip_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`vpn_ip_v1.sample.mmdb`](vpn_ip_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

VPN IP has the ranges commercial VPN services send their users' traffic out from, IPv4 and IPv6 in one file. In general a visitor on a VPN shows you the VPN server's country and network rather than their own, so a rule that relies on either needs to know that first.

`provider` is the service that runs the range, and [VPN Provider](https://docs.internetdata.io/database/vpn-ip/vpn-provider?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=vpn-ip) gives its name and homepage. It's empty where the range isn't tied to a named provider yet. `confidence` is how sure we are that the range is the provider's, so filter on `high` where a false positive costs you more than a miss. `last_seen` is the last day we observed it, which lets you set your own cutoff for how old a row may be.

[VPN IP Extended](https://docs.internetdata.io/database/vpn-ip/vpn-ip-extended?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=vpn-ip) has the same ranges with the kind of evidence behind each one.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `start_ip` | `ipaddress` | Start IP of the IP range. | `1.0.7.231` |
| `end_ip` | `ipaddress` | End IP of the IP range. | `1.0.7.231` |
| `provider` | `string` | Commercial VPN provider's unique ID. | `draytek` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `low` |
| `last_seen` | `date` | Last time this observation was made. | `2026-12-25` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | Commercial VPN provider's unique ID. | `draytek` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `low` |
| `last_seen` | `date` | Last time this observation was made. | `2026-12-25` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=VPN+IP+Database+evaluation&products=VPN+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=vpn-ip) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=vpn_ip_v1&format=csvgz" \
  -o "vpn_ip_v1.csv.gz.new" && mv "vpn_ip_v1.csv.gz.new" "vpn_ip_v1.csv.gz"
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=vpn_ip_v1&format=mmdb" \
  -o "vpn_ip_v1.mmdb.new" && mv "vpn_ip_v1.mmdb.new" "vpn_ip_v1.mmdb"
```

Today's sample is on [its page](https://internetdata.io/databases/vpn-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=vpn-ip), cut from the latest build.

Back to [all InternetData sample databases](../).
