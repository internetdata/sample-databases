# ASN Whois

The registry record of every AS number, with its holder and contacts.

| Field | Value |
| --- | --- |
| ID | `asn_whois_v1` |
| Formats | `csvgz` |
| Update frequency | Daily |
| Full database | 119,200 entries, 13.1 MB as CSV, on 2027-01-02 |
| This sample | 100 rows from the 2027-01-02 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=ASN+Whois+Database+evaluation&products=ASN+Whois+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=asn-whois) |
| Docs | [docs.internetdata.io/database/asn-whois](https://docs.internetdata.io/database/asn-whois?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=asn-whois) |

## Files

- [`asn_whois_v1.sample.csv`](asn_whois_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`asn_whois_v1.sample.csv.gz`](asn_whois_v1.sample.csv.gz): the same rows gzipped, as the full database ships

## Overview

One row per AS number, taken from the registry that delegated it. Where another registry keeps a stub that points elsewhere, or a national registry shares the record with APNIC, the delegating registry's record is the one published.

Contacts are resolved to names, emails and phone numbers: admin and technical from the record, else its organization (for RIPE, role accounts only, leaving out redacted personal contacts); abuse from the record, else its incident response team, else its organization or an abuse or operations mailbox on its contacts. Where privacy rules withhold a personal contact's details, those fields stay empty.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `asn` | `integer` | Autonomous System Number. | `14` |
| `handle` | `string` | The AS name the registry holds (as-name), e.g. HETZNER-AS. | `COLUMBIA-GW` |
| `name` | `string` | Name of the holding organization, else the name the ASN dataset gives it. | `Columbia University` |
| `org` | `string` | The registry's handle for the holding organization. | `COLUMB` |
| `country` | `string` | ISO 3166 country code the registry assigned the ASN to. | `US` |
| `source` | `string` | The registry the record comes from: arin, ripe, apnic, lacnic, afrinic, jpnic, krnic or idnic. | `arin` |
| `status` | `string` | The registry's status for the ASN. | `ASSIGNED` |
| `created` | `date` | When the registry created the record. A network whose registry record has no date carries the day its AS number was handed out; empty where neither is recorded. | `1991-05-24` |
| `updated` | `date` | When the registry last changed the record. | `2010-06-28` |
| `descr` | `string` | The record's description lines, joined with " / ". | `Bangla Phone Ltd` |
| `remarks` | `string` | The record's remarks (and for ARIN, its organization's comments), joined with " / ", without the notices registries add to every record. |  |
| `admin` | `string` | Handles of the administrative contacts, pipe-separated. | `BPLn1-AP` |
| `tech` | `string` | Handles of the technical contacts, pipe-separated. | `DA817-ORG-ARIN` |
| `abuse` | `string` | Handles of the abuse contacts, pipe-separated. | `ABDR-RIPE` |
| `maintainer` | `string` | Handles of the maintainers allowed to change the record, pipe-separated. | `RIPE-NCC-END-MNT\|DARKNESS-REIGNS-MNT` |
| `maintainer_email` | `string` | Emails of the record's maintainers, pipe-separated, where the registry publishes them (APNIC, IDNIC). | `helpdesk@apnic.net` |
| `abuse_email` | `string` | Email of the ASN's abuse contact. | `abuse@columbia.edu` |
| `abuse_name` | `string` | Name of the ASN's abuse contact. | `COLUMBIA UNIVERSITY ABUSE CONTACT` |
| `abuse_phone` | `string` | Phone number of the ASN's abuse contact. | `+1-212-854-1919` |
| `abuse_kind` | `string` | What the abuse contact is: person, role (a role account) or irt (an incident response team). LACNIC registers every contact as a person, so about one in six of its person rows is really a team or a company. Empty where the record names no abuse contact or states no contact kind. | `role` |
| `abuse_country` | `string` | ISO 3166 country code of the abuse contact, where the registry states one (ARIN, APNIC, IDNIC). | `US` |
| `abuse_city` | `string` | City of the abuse contact, where the registry states one (ARIN). | `NEW YORK` |
| `admin_name` | `string` | Name of the administrative contact. | `Columbia University Computer Operations` |
| `admin_email` | `string` | Email of the administrative contact. | `noc@columbia.edu` |
| `admin_phone` | `string` | Phone number of the administrative contact. | `+1-212-854-1919` |
| `admin_kind` | `string` | What the administrative contact is: person or role (a role account). LACNIC registers every contact as a person, so about one in six of its person rows is really a team or a company. Empty where the record names no administrative contact. | `role` |
| `admin_country` | `string` | ISO 3166 country code of the administrative contact, where the registry states one (ARIN, APNIC, IDNIC). | `US` |
| `admin_city` | `string` | City of the administrative contact, where the registry states one (ARIN). | `NEW YORK` |
| `tech_name` | `string` | Name of the technical contact. | `Columbia University Computer Operations` |
| `tech_email` | `string` | Email of the technical contact. | `noc@columbia.edu` |
| `tech_phone` | `string` | Phone number of the technical contact. | `+1-212-854-1919` |
| `tech_kind` | `string` | What the technical contact is: person or role (a role account). LACNIC registers every contact as a person, so about one in six of its person rows is really a team or a company. Empty where the record names no technical contact. | `role` |
| `tech_country` | `string` | ISO 3166 country code of the technical contact, where the registry states one (ARIN, APNIC, IDNIC). | `US` |
| `tech_city` | `string` | City of the technical contact, where the registry states one (ARIN). | `NEW YORK` |
| `org_name` | `string` | Name of the holding organization. | `Columbia University` |
| `org_address` | `string` | Postal address of the holding organization. | `612 W 115TH ST, NEW YORK, NY, 10025` |
| `org_country` | `string` | ISO 3166 country code of the holding organization. | `US` |
| `org_city` | `string` | City of the holding organization, where the registry states one (ARIN). | `NEW YORK` |
| `abuse_validated` | `boolean` | 1 when ARIN reports that the abuse contact answered its yearly validation, else empty. The other registries publish no such state. | `1` |
| `abuse_unvalidated_since` | `date` | The date since which the abuse contact has not answered ARIN's yearly validation; empty when it has, or where the registry does not say. | `2010-06-10` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=ASN+Whois+Database+evaluation&products=ASN+Whois+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=asn-whois) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=asn_whois_v1&format=csvgz" \
  -o "asn_whois_v1.csv.gz.new" && mv "asn_whois_v1.csv.gz.new" "asn_whois_v1.csv.gz"
```

Today's sample is on [its page](https://internetdata.io/databases/asn-whois?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=asn-whois), cut from the latest build.

Back to [all InternetData sample databases](../).
