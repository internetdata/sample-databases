# Datacenter Proxy IP 1d

Datacenter-hosted proxy IPs seen in the last 24 hours, with provider attribution.

| Field | Value |
| --- | --- |
| ID | `dcproxy_ip_1d_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 726,712 entries, 1.99 MB as CSV and 708 KB as MMDB, on 2026-11-30 |
| This sample | 100 rows from the 2026-11-30 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) |
| Docs | [docs.internetdata.io/database/dcproxy-ip/dcproxy-ip-1d](https://docs.internetdata.io/database/dcproxy-ip/dcproxy-ip-1d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) |

## Files

- [`dcproxy_ip_1d_v1.sample.csv`](dcproxy_ip_1d_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`dcproxy_ip_1d_v1.sample.csv.gz`](dcproxy_ip_1d_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`dcproxy_ip_1d_v1.sample.mmdb`](dcproxy_ip_1d_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

For filtering automation sent through rented datacenter proxies rather than by a real end user.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address a datacenter proxy service sells or runs on. | `1.160.157.85` |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `dataimpulse` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-11-29` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-11-29` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `1` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `100` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `dataimpulse` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-11-29` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-11-29` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `1` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `100` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) to test the whole file first. With a licensed API key:

```bash
curl -L -o dcproxy_ip_1d_v1.csv.gz "https://internetdata.io/api/v2/database/download?id=dcproxy_ip_1d_v1&format=csvgz&apikey=$APIKEY"
curl -L -o dcproxy_ip_1d_v1.mmdb "https://internetdata.io/api/v2/database/download?id=dcproxy_ip_1d_v1&format=mmdb&apikey=$APIKEY"
```

It's part of [Datacenter Proxy IP](https://internetdata.io/databases/datacenter-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) on internetdata.io.

Back to [all InternetData sample databases](../).
