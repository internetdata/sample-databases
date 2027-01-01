# Relay IP

IPs of privacy relays and enterprise web gateways.

| Field | Value |
| --- | --- |
| ID | `relay_ip_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 188,937 entries, 1.24 MB as CSV and 1.22 MB as MMDB, on 2027-01-01 |
| This sample | 100 rows from the 2027-01-01 build |
| License | This sample and the full database: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Docs | [docs.internetdata.io/database/relay-ip/relay-ip](https://docs.internetdata.io/database/relay-ip/relay-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=relay-ip) |

## Files

- [`relay_ip_v1.sample.csv`](relay_ip_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`relay_ip_v1.sample.csv.gz`](relay_ip_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`relay_ip_v1.sample.mmdb`](relay_ip_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

IPs of privacy relays, such as iCloud Private Relay, and of enterprise web gateways, such as Zscaler. Use it to tell relayed traffic from direct traffic without blocking it outright: relay users are typically real people with a privacy setting on, and a gateway carries a company's staff at work.

Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), like every Open database, commercial use included. If you share the data itself, name InternetData, with a link to [internetdata.io](https://internetdata.io/?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=relay-ip), and the license, with a link to it. A changed copy that you publish keeps that license.

Relay IP is also [on GitHub](https://github.com/internetdata/relay-ip-database), where you can download the same files with no account, or as a plain list of ranges.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `start_ip` | `ipaddress` | Start IP of the IP range. | `1.37.66.210` |
| `end_ip` | `ipaddress` | End IP of the IP range. | `1.37.66.210` |
| `provider` | `string` | Relay/proxy provider's unique ID. | `akamai_secure_internet_access` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `medium` |
| `last_seen` | `date` | Last time this observation was made. | `2026-12-18` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | Relay/proxy provider's unique ID. | `akamai_secure_internet_access` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `medium` |
| `last_seen` | `date` | Last time this observation was made. | `2026-12-18` |

## The full database

Relay IP is an Open database, free under CC BY-SA 4.0 with an InternetData account: [sign up](https://internetdata.io/signup?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=relay-ip), then with your API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=relay_ip_v1&format=csvgz" \
  -o "relay_ip_v1.csv.gz.new" && mv "relay_ip_v1.csv.gz.new" "relay_ip_v1.csv.gz"
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=relay_ip_v1&format=mmdb" \
  -o "relay_ip_v1.mmdb.new" && mv "relay_ip_v1.mmdb.new" "relay_ip_v1.mmdb"
```

Today's sample is on [its page](https://internetdata.io/databases/relay-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=relay-ip), cut from the latest build.

Back to [all InternetData sample databases](../).
