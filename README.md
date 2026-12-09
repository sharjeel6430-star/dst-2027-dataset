# Daylight saving time 2027: clock changes by country and time zone

An open dataset of the 2027 daylight saving time (clock change) dates for 247 countries and territories and 418 IANA time zones, as CSV and JSON.

- Data version: IANA tz database (tzdb) **2026e**, as of **2026-11-20**
- Files: `dst-2027.csv` (542 rows) and `dst-2027.json` (nested by country)
- Browse and search it online: https://zonebridgetime.com/guides/daylight-saving-time-2027
- Licence: CC BY 4.0 (see `LICENSE.md`). Please credit "ZoneBridge" with a link to https://zonebridgetime.com

## What is in it

Each CSV row is one IANA time zone and one clock change (or a note that the zone has none in 2027).

| Column | Meaning |
| --- | --- |
| `year` | Always 2027 |
| `tzdb_version` | IANA tz database release used (2026e) |
| `country_code` | ISO 3166-1 alpha-2 country or territory code |
| `country` | Country or territory name |
| `zone_id` | IANA time zone ID, for example `Europe/Berlin` |
| `result` | `clock change` or `no projected offset change` |
| `direction` | `forward` (spring) or `back` (autumn); blank when there is no change |
| `local_date` | Local calendar date of the change |
| `clock_from`, `clock_to` | Local clock time before and after the change |
| `utc_instant` | The moment of the change in UTC |
| `utc_offset_before`, `utc_offset_after` | UTC offset before and after the change |

Summary: 542 rows, of which 248 are clock changes and 294 are zones with no projected offset change in 2027. Examples: New York moves forward on 2027-03-14 and back on 2027-11-07; Berlin moves forward on 2027-03-28 and back on 2027-10-31.

## Caveats

- These are projected from tzdb 2026e. Governments can change their rules at short notice, and later tzdb releases may differ. Check the version and date above before relying on it.
- The data is informational. It is not an official source and comes with no warranty.
- Zones are listed by IANA ID, so a country with several zones has several rows.

## Source and credit

Derived from the IANA Time Zone Database (https://www.iana.org/time-zones), which is in the public domain. The compilation, structure and column definitions in this repository are by ZoneBridge and are licensed CC BY 4.0.

Suggested credit: "Daylight saving time 2027 dataset by ZoneBridge (https://zonebridgetime.com), derived from IANA tzdb 2026e."

## Issues

Found a mistake or a missing zone? Open an issue here, or use the contact form at https://zonebridgetime.com/contact.
