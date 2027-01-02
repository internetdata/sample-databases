# IP Abuse Contact

Who takes abuse reports for every address range, with the email, phone and address.

| Field | Value |
| --- | --- |
| ID | `ip_abuse_contact_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 4,227,510 entries, 69.1 MB as CSV and 250 MB as MMDB, on 2027-01-01 |
| This sample | 100 rows from the 2027-01-01 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=IP+Abuse+Contact+Database+evaluation&products=IP+Abuse+Contact+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ip-abuse-contact) |
| Docs | [docs.internetdata.io/database/ip-abuse-contact](https://docs.internetdata.io/database/ip-abuse-contact?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ip-abuse-contact) |

## Files

- [`ip_abuse_contact_v1.sample.csv`](ip_abuse_contact_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`ip_abuse_contact_v1.sample.csv.gz`](ip_abuse_contact_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`ip_abuse_contact_v1.sample.mmdb`](ip_abuse_contact_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

For each address range, the contact that takes its abuse reports. Where several blocks cover an address, it's the contact of the most specific one that names one. `network` is the block whose record named it, which can be larger than the range when the range inherits a parent's contact.

Registry placeholders, the masked or dummy emails, phone numbers and addresses, are removed rather than passed on.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `start_ip` | `ipaddress` | Start IP of the IP range. | `1.0.64.0` |
| `end_ip` | `ipaddress` | End IP of the IP range. | `1.0.127.255` |
| `network` | `string` | The original registry network block the contact was derived from. | `1.0.64.0-1.0.127.255` |
| `name` | `string` | Abuse contact name (falls back to the holder organization name). | `Enecom,Inc.` |
| `email` | `string` | Abuse contact email address. | `abuse@ene.megaegg.ne.jp` |
| `phone` | `string` | Abuse contact phone number, when published. | `+81-50-8201-2351` |
| `country` | `string` | ISO country code of the network. | `JP` |
| `address` | `string` | Abuse contact postal address, when published. | `3-5-1, Futabanosato, Higashi-ku, Hiroshi...` |
| `validated` | `boolean` | 1 when ARIN reports that the contact answered its yearly validation, else empty. The other registries publish no such state. | `1` |
| `unvalidated_since` | `date` | The date since which the contact has not answered ARIN's yearly validation; empty when it has, or where the registry does not say. | `2016-03-16` |
| `kind` | `string` | What the abuse contact is: role (a role account), irt (an incident response team), person (one person), or registry (an RIR or NIR's own desk, where the holder publishes no contact). LACNIC registers every contact as a person, so about one in six of its person rows is really a team or a company. Empty where the source does not state a kind. | `role` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `network` | `string` | The original registry network block the contact was derived from. | `1.0.64.0-1.0.127.255` |
| `name` | `string` | Abuse contact name (falls back to the holder organization name). | `Enecom,Inc.` |
| `email` | `string` | Abuse contact email address. | `abuse@ene.megaegg.ne.jp` |
| `phone` | `string` | Abuse contact phone number, when published. | `+81-50-8201-2351` |
| `country` | `string` | ISO country code of the network. | `JP` |
| `address` | `string` | Abuse contact postal address, when published. | `3-5-1, Futabanosato, Higashi-ku, Hiroshi...` |
| `validated` | `boolean` | 1 when ARIN reports that the contact answered its yearly validation, else empty. The other registries publish no such state. | `1` |
| `unvalidated_since` | `date` | The date since which the contact has not answered ARIN's yearly validation; empty when it has, or where the registry does not say. | `2016-03-16` |
| `kind` | `string` | What the abuse contact is: role (a role account), irt (an incident response team), person (one person), or registry (an RIR or NIR's own desk, where the holder publishes no contact). LACNIC registers every contact as a person, so about one in six of its person rows is really a team or a company. Empty where the source does not state a kind. | `role` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=IP+Abuse+Contact+Database+evaluation&products=IP+Abuse+Contact+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ip-abuse-contact) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=ip_abuse_contact_v1&format=csvgz" \
  -o "ip_abuse_contact_v1.csv.gz.new" && mv "ip_abuse_contact_v1.csv.gz.new" "ip_abuse_contact_v1.csv.gz"
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=ip_abuse_contact_v1&format=mmdb" \
  -o "ip_abuse_contact_v1.mmdb.new" && mv "ip_abuse_contact_v1.mmdb.new" "ip_abuse_contact_v1.mmdb"
```

Today's sample is on [its page](https://internetdata.io/databases/ip-abuse-contact?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ip-abuse-contact), cut from the latest build.

Back to [all InternetData sample databases](../).
