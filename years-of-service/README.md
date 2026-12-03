# Years of service — Montana Legislature

How long each member of the Montana Legislature has served, counting both chambers, as of the 2027 session (the 70th Legislature). 150 members: 100 in the House, 50 in the Senate.

Generated 2 December 2026.

## Files

| File | Contents |
| --- | --- |
| `years-of-service-2027.csv` | One row per member: party, chamber, district, first year, total years, House years, Senate years, chamber switches, years in the current chamber in the last 16, term-limit standing |
| `years-of-service-2027.pdf` | The same list, with every member's stints listed under their name |
| `years-of-service-2027.json` | The same list with every member's stints, each with its source link, plus session totals |

Members are listed longest-serving first.

## How it's counted

Whole years, from the January a stint in a chamber began to the January it ended. A stint still running is counted to January 2027, so the 2027 session itself adds nothing.

Service is known by regular session (odd years), so each session served counts as two years. A member who was appointed or who left part-way through a two-year period is counted for the whole period, except where an appointment date was confirmed and the start year corrected; those rows say so in their notes.

"Term limit" applies the Montana Constitution, Article IV, section 8: a member may not serve 8 or more years in any 16-year period in the same chamber, measured at the end of the current term. "Last allowed term" means the member reaches that limit when the current term ends.

## Sources

- The Legislature's archived member pages at [archive.legmt.gov](https://archive.legmt.gov/legislator-information/), which list every regular session a member sat in. This is the primary source for service through 2023.
- The Legislature's current member records at [legmt.gov](https://legmt.gov/legislators) for the 2025 and 2027 sessions.
- LegiScan session rosters as a cross-check.
- News reports and Ballotpedia for mid-term appointments and for confirming that a returning member is the same person as a former member of the same name. Those rows carry the link in their notes.

Every stint in the JSON file has a `source_url`.

## Limits

- 74 members show no service before their current run. Their names were checked against the archived rosters back to the 2003 session; service that ended before then would not appear.
- Counting is by session, not by day. A member appointed late in a two-year period can be credited with more time than they sat.
- The figures are as of the 2027 session and do not update on their own.

Shared terms are defined in [METHODS.md](../METHODS.md).

## Corrections

Corrections are welcome: open an issue with a source.
