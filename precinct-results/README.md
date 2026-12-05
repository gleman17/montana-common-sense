# Precinct results — Montana elections, 2018–2026

Votes for every candidate and ballot question in every Montana precinct, for the primary and general elections from 2018 to 2026. One row per race, precinct and candidate: 271,739 rows across 10 elections.

Generated 5 December 2026.

## Files

| File | Contents |
| --- | --- |
| `precinct-results-2018-2026.csv` | One row per election, race, precinct and candidate: year, election, election date, category, race, district, county, precinct, candidate, party, votes, and the total votes cast in that race in that precinct |

This dataset is CSV only. At this size a JSON copy and a PDF would add bulk without adding anything.

| Year | Election | Date | Rows | Contests | Precincts | County and local races |
| --- | --- | --- | --- | --- | --- | --- |
| 2018 | Primary | 2018-06-05 | 24,527 | 614 | 669 | Yes |
| 2018 | General | 2018-11-06 | 14,595 | 506 | 669 | Yes |
| 2020 | Primary | 2020-06-02 | 40,922 | 508 | 663 | Yes |
| 2020 | General | 2020-11-03 | 29,386 | 335 | 663 | Yes |
| 2022 | Primary | 2022-06-07 | 20,781 | 637 | 663 | Yes |
| 2022 | General | 2022-11-08 | 18,663 | 614 | 663 | Yes |
| 2024 | Primary | 2024-06-04 | 44,910 | 783 | 728 | Yes |
| 2024 | General | 2024-11-05 | 38,778 | 392 | 727 | Yes |
| 2026 | Primary | 2026-06-02 | 24,244 | 631 | 728 | Yes |
| 2026 | General | 2026-11-03 | 14,933 | 146 | 728 | No |

Rows are in date order by election, then in ballot order: federal, statewide offices, Public Service Commission, Supreme Court, district court, State Senate, State House, ballot issues, county and local.

## How it's counted

**Votes.** As published by the Montana Secretary of State for each precinct. Nothing is estimated or adjusted.

**Precinct race total.** The sum of the votes for every candidate in that race in that precinct. It is added up from the rows; it is not the number of ballots cast, and it leaves out undervotes and overvotes.

**Primaries.** A primary decides each party's nominee separately, so each party's contest is its own race, named for example "UNITED STATES SENATOR — Republican". Nonpartisan contests are one race.

**Category.** Assigned from the race name and district: Federal, Statewide Offices, Public Service Commissioner, State Supreme Court, District Court Judge, State Senate, State House, Ballot Issues, or County & Local.

**District.** For 2024 and 2026 the state's file gives each race's district. For 2018, 2020 and 2022 it does not, so it is worked out: the district number in a legislative race's name; "Montana" for a race on every county's ballot with the same candidates; the district named in a congressional, Public Service Commission or district court race.

**County and local races.** The same office name appears in many counties ("COUNTY ATTORNEY"), so each county's race is kept separate and its district is the county, for example "GALLATIN COUNTY". A local race that crosses a county line appears once per county.

**Party.** As given in the state's file, with spellings made consistent: Republican, Democrat, Libertarian, Green, Independent, We The People, Non-Partisan. Blank for ballot questions.

**Names.** Candidate, race and precinct names are the state's, unchanged. County names are upper case, with one spelling per county.

**Rows the state published twice.** Where the state's file lists the same precinct, race and candidate more than once with different votes (an unlabelled recount), every set is kept. The second set is a separate race whose name ends "[set 2 of repeated rows in state file]". The file does not say which set is the certified one.

- 2022 General, CASCADE County: CLERK AND RECORDER/AUDITOR/SURVEYOR [set 2 of repeated rows in state file]

Shared terms are defined in [METHODS.md](../METHODS.md).

## Sources

All figures are public records of the Montana Secretary of State, published at [sosmt.gov/elections/results](https://sosmt.gov/elections/results/).

- 2018 Primary: [Precinct by Precinct workbook](https://sosmt.gov/docs/32/results/57542/2018-primary-precinct-by-precinct-votes).
- 2018 General: [Precinct by Precinct workbook](https://sosmt.gov/wp-content/uploads/2018-GeneralPrecinct-by-Precinct_Votes.xlsx).
- 2020 Primary: [Precinct by Precinct workbook](https://sosmt.gov/wp-content/uploads/2020_Primary_PrecinctByPrecinct.xlsx).
- 2020 General: [Precinct by Precinct workbook](https://sosmt.gov/wp-content/uploads/2020_General_Precinct-by-Precinct.xlsx).
- 2022 Primary: [Precinct by Precinct workbook](https://sosmt.gov/docs/32/results/63309/2022-primary-precinct-by-precinct).
- 2022 General: [Precinct by Precinct workbook](https://sosmt.gov/docs/32/results/66993/2022_general_precinct_by_precinct).
- 2024 Primary: [Precinct by Precinct workbook](https://sosmt.gov/docs/32/results/64925/2024-primary-precinct-by-precinct).
- 2024 General: [Precinct by Precinct workbook](https://sosmt.gov/docs/32/results/66992/2024_general_precinct_by_precinct).
- 2026 Primary: [Precinct by Precinct workbook](https://sosmt.gov/docs/31/post-election/76697/2026-primary-election-precinct-by-precinct-report).
- 2026 General: the Secretary of State's results site, [electionresults.mt.gov](https://electionresults.mt.gov/), precinct-level export.

The workbooks were downloaded from the Internet Archive's copies of those pages.

## Limits

- 2026 General came from the results site, not the certified workbook, and covers federal, state, legislative and judicial races and statewide ballot issues only. It has no county or local races.
- Precinct names and boundaries change between elections, most of all after redistricting. A precinct name in one year is not necessarily the same area in another.
- Districts for 2018, 2020 and 2022 are worked out from the race name, as described above. A wrong inference would put a race under the wrong district or category; the votes would be unaffected.
- Write-in votes appear only where the state's file lists them.
- Statewide totals added up from these rows were checked against published results for a handful of races, not for every race.
- The file is a snapshot as of the generated date and does not update on its own.

## Corrections

Corrections are welcome: open an issue with a source.
