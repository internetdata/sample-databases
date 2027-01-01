# Tor IP

Currently-active Tor node IPs.

| Field | Value |
| --- | --- |
| ID | `tor_ip_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 8,985 entries, 78.5 KB as CSV and 852 KB as MMDB, on 2027-01-01 |
| This sample | 100 rows from the 2027-01-01 build |
| License | This sample and the full database: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Docs | [docs.internetdata.io/database/tor-ip](https://docs.internetdata.io/database/tor-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=tor-ip) |

## Files

- [`tor_ip_v1.sample.csv`](tor_ip_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`tor_ip_v1.sample.csv.gz`](tor_ip_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`tor_ip_v1.sample.mmdb`](tor_ip_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Tor IP has every public Tor node: the exits Tor traffic leaves the network from, and the guard and middle relays before them. In general you can't tell who is behind a request from an exit, since the address belongs to the node, so most teams send that traffic to an extra check.

The file is rebuilt every day and a node that leaves the network drops out within a week, so a departed node stops matching. Most rows are a single address, with `start_ip` and `end_ip` the same. A match means the address is a Tor node, and whether to block it, challenge it or let it through is your policy.

Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), like every Open database, commercial use included. If you share the data itself, name InternetData, with a link to [internetdata.io](https://internetdata.io/?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=tor-ip), and the license, with a link to it. A changed copy that you publish keeps that license.

Tor IP is also [on GitHub](https://github.com/internetdata/tor-ip-database), where you can download the same files with no account, or point a firewall at a plain list.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `start_ip` | `ipaddress` | Start IP of the Tor node IP range. | `2.7.166.0` |
| `end_ip` | `ipaddress` | End IP of the Tor node IP range. | `2.7.166.0` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `high` |
| `last_seen` | `date` | Last time this observation was made. | `2027-01-01` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `confidence` | `string` | Confidence of the correctness of this observation. | `high` |
| `last_seen` | `date` | Last time this observation was made. | `2027-01-01` |

## The full database

Tor IP is an Open database, free under CC BY-SA 4.0 with an InternetData account: [sign up](https://internetdata.io/signup?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=tor-ip), then with your API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=tor_ip_v1&format=csvgz" \
  -o "tor_ip_v1.csv.gz.new" && mv "tor_ip_v1.csv.gz.new" "tor_ip_v1.csv.gz"
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=tor_ip_v1&format=mmdb" \
  -o "tor_ip_v1.mmdb.new" && mv "tor_ip_v1.mmdb.new" "tor_ip_v1.mmdb"
```

Today's sample is on [its page](https://internetdata.io/databases/tor-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=tor-ip), cut from the latest build.

Back to [all InternetData sample databases](../).
