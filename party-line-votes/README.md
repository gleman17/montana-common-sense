# Party-line votes — Montana Legislature, 2025 session

How often each member of the 2025 Montana Legislature voted with their own party when the two parties disagreed. 154 members, 1,160 contested votes, 7,305 votes cast with the other party's majority.

Generated 2 December 2026.

## Files

| File | Contents |
| --- | --- |
| `party-line-votes-2025-members.csv` | One row per member: party, chamber, district, contested votes, votes with the other party, with-party rate, notes |
| `party-line-votes-2025-contested-votes.csv` | One row per contested vote: bill, date, chamber, motion, vote type, each party's yes and no counts, result, source link |
| `party-line-votes-2025-crossovers.csv` | One row per member per contested vote on which the member voted with the other party's majority |
| `party-line-votes-2025.json` | All three tables plus group totals, with a `source_url` on every vote |
| `party-line-votes-2025.pdf` | Group totals, then members sorted by with-party rate within each chamber and party |

Group totals:

| Group | Members with recorded votes | Contested votes | Votes with other party | With-party rate |
| --- | ---: | ---: | ---: | ---: |
| House Democrats | 42 | 16,989 | 994 | 94.1% |
| Senate Democrats | 18 | 6,669 | 501 | 92.5% |
| House Republicans | 59 | 23,452 | 3,599 | 84.7% |
| Senate Republicans | 32 | 11,865 | 2,211 | 81.4% |
| All Democrats | 60 | 23,658 | 1,495 | 93.7% |
| All Republicans | 91 | 35,317 | 5,810 | 83.5% |

A group's rate is its members' contested votes pooled together, not the average of their individual rates.

## How it's counted

**Contested vote.** A contested vote is one where a majority of the Democrats voting and a majority of the Republicans voting were on opposite sides. Only yes and no votes are counted; absences, excusals and abstentions are ignored. A vote where either party split evenly is not contested.

**Crossing.** A member crossed on a contested vote when they voted with the other party's majority and against their own party's majority.

**One vote per bill per member.** Each member is counted once per bill, on the last yes or no vote they cast on it. So "Contested votes" is the number of bills on which that member's last vote was contested. Procedural motions (floor amendments, cloture, reconsideration, tabling, taking from the table, rereferral) are left out before that last vote is chosen. Two members can have different last votes on the same bill, which is why members of the same chamber have slightly different totals.

**With-party rate.** The share of a member's contested votes on which they did not cross.

**These rates are a floor.** They cover contested votes only. Most votes in a session are unanimous or bipartisan, and on those nearly every member votes with their own party's majority. Counting them would raise every member's rate.

**Vote types are inferred.** The source data carries no explicit vote type. The "Vote type" column is assigned by the application that produced these files: a vote with at least 90 House members or 45 Senate members recorded is treated as a floor vote, anything smaller as a committee vote, and second and third readings are inferred from the order of passage votes on a bill. Treat the labels as best effort. The labels are `2nd reading (inferred)`, `3rd reading (inferred)`, `passage vote (inferred)`, `floor vote` and `committee vote`.

**Committee votes are included.** 1,115 of the contested votes are floor votes and 45 are committee votes. A committee vote appears when it was a member's last recorded vote on a bill. On those rows the party counts are of committee members only.

**Every kind of measure is included.** Contested votes include study resolutions, joint resolutions and minor bills alongside major ones. No vote is weighted by importance.

**Members with a note.** These rows carry a note in the members file:

- Katie Fire Thunder (House district 59): No recorded votes in the session.
- Ron Marshall (House district 87): Partial session: recorded votes from 2025-01-09 to 2025-03-03. The district was also represented by Terry Nelson.
- Terry Nelson (House district 87): Partial session: recorded votes from 2025-03-17 to 2025-04-30. The district was also represented by Ron Marshall.
- Mark Reinschmidt (House district 75): No recorded votes in the session.
- Stacy Zinn (House district 52): No recorded votes in the session.

Shared terms are defined in [METHODS.md](../METHODS.md).

## Sources

- Roll-call votes, bills and member records for the 2025 session come from [Open States](https://open.pluralpolicy.com/), which collects them from the Montana Legislature's public records. Open States publishes its data under a public domain dedication and asks for, but does not require, attribution. Nothing here is affiliated with or endorsed by Open States or Plural.
- The underlying roll calls are public records of the Montana Legislature, published at [legmt.gov](https://legmt.gov) and [bills.legmt.gov](https://bills.legmt.gov).

Every contested vote has a source link to its Open States vote page.

## Limits

- The figures are only as complete as the source roll calls. A vote missing from the source is missing here.
- Party is the party recorded for the member for the 2025 session.
- A with-party rate says how often a member voted with their party's majority on contested votes. It says nothing about why, or about which votes mattered most.
- Members who served part of the session have fewer contested votes, so their rates rest on less.
- The files are a snapshot as of the generated date and do not update on their own.

## Corrections

Corrections are welcome: open an issue with a source.
