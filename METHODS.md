# Methods

Definitions shared by every dataset in this repository. Each dataset's own README says how its figures are counted; this page defines the words they use.

## Repository layout

- One top-level folder per dataset, named in lower case with hyphens.
- Files are named `{dataset}-{session}-{part}.{ext}`, for example `party-line-votes-2025-members.csv`. A dataset with a single table leaves the part out. Election datasets use the election year or span of years in place of the session, for example `precinct-results-2010-2026.csv`.
- Each dataset ships as CSV, JSON and PDF. A dataset too large for that to be useful ships as CSV only and says so in its README. CSV column headings are plain words. JSON keys are lower case with underscores, and a row carries a `source_url` wherever it has one.
- Each dataset folder has a README with the same sections in the same order: what it is, Files, How it's counted, Sources, Limits, Corrections.

## Session

The Montana Legislature meets in regular session in odd-numbered years, starting in January. A session is named by its year: the 2025 session is the 69th Legislature, the 2027 session the 70th. Special sessions are not included unless a dataset says so.

## Chamber

"House" is the Montana House of Representatives (100 districts). "Senate" is the Montana Senate (50 districts). Districts are written as numbers; "HD 60" and "SD 32" mean House District 60 and Senate District 32.

## Party

Parties are written "Democratic" and "Republican", as recorded for the member for that session. A member who served in more than one session has one record per session, so a change of party, district or chamber between sessions is kept.

## Vote options

A member's vote is recorded as yes, no, absent, excused or abstain. Only yes and no votes are counted in any tally or rate. An absence, excusal or abstention never counts for or against anything.

## Contested vote

A contested vote is one where a majority of the Democrats voting and a majority of the Republicans voting were on opposite sides. If either party split evenly, or had nobody voting yes or no, the vote is not contested. Unanimous votes and votes where both parties' majorities agreed are not contested.

## Procedural motions

Procedural motions are left out of vote counts: floor amendments, cloture, reconsideration, tabling, taking a bill from the table, and rereferral to committee. They are recognised by the wording of the motion.

## How floor votes are identified

The source roll-call data does not say whether a vote was taken on the floor or in a committee, or which reading it was. The labels in these datasets are inferred:

- A vote with at least 90 House members or at least 45 Senate members recorded is treated as a floor vote. Anything smaller is treated as a committee vote.
- Within each chamber, a bill's floor passage votes are put in date order. The first is labelled second reading and the next third reading; any after that are labelled passage votes. These carry "(inferred)" in the label.
- Other floor votes are labelled "floor vote".

These labels are best effort. A floor vote with many members absent could be labelled a committee vote, and an unusual sequence of votes on a bill could put a reading label on the wrong vote.

## Dates

Dates are written year-month-day (2025-04-17). Each dataset's README gives the date its files were generated; files are snapshots and do not update on their own.
