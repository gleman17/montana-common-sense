# Vote reversals — Montana Legislature, 2025 session

How often each member of the 2025 Montana Legislature voted one way on a measure's second reading and the other way on its third reading. 154 members, 2,298 pairs of second and third reading votes, 8,535 reversals.

**A reversal count does not say why a vote changed.** A member may have learned something between the two votes, heard from constituents, voted yes on second reading to keep a bill alive for amendment or debate, been asked by their caucus, or pressed the wrong button. Nothing in these files tells those apart.

Generated 23 December 2026.

## Files

| File | Contents |
| --- | --- |
| `vote-reversals-2025-members.csv` | One row per member: party, chamber, district, paired votes, total reversals, yes to no, no to yes, the same two where the third reading passed, reversal rate, rank in chamber, rank in chamber and party, notes |
| `vote-reversals-2025-reversals.csv` | One row per reversal: member, bill, what the votes were on, the second and third reading date, motion, member's vote and tally, whether a floor amendment was adopted between the two, whether the third reading passed, source links |
| `vote-reversals-2025-paired-votes.csv` | One row per pair of second and third reading votes, whether or not anyone reversed on it, with the number of members who did |
| `vote-reversals-2025.json` | All three tables plus group totals, vote counts and the calibration check |
| `vote-reversals-2025.pdf` | Group totals, then members by chamber, most reversals first |
| `excused-votes-2025.json` | The yes and no votes the Legislature recorded while the member was excused, by roll-call number (see Votes recorded while excused) |

Group totals:

| Group | Members with paired votes | With at least one reversal | Total reversals | Median per member | Mean per member | Reversal rate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| House Democrats | 42 | 42 | 2,456 | 55.5 | 58.5 | 5.1% |
| House Republicans | 59 | 59 | 2,980 | 45 | 50.5 | 4.4% |
| House, all members | 101 | 101 | 5,436 | 54 | 53.8 | 4.7% |
| Senate Democrats | 18 | 18 | 1,288 | 62.5 | 71.6 | 6.7% |
| Senate Republicans | 32 | 32 | 1,811 | 51.5 | 56.6 | 5.3% |
| Senate, all members | 50 | 50 | 3,099 | 53.5 | 62.0 | 5.8% |

A group's rate pools its members' paired votes; it is not the average of their individual rates.

## How it's counted

**Reversal.** A reversal is a member voting yes or no on a measure's second reading and the opposite on the third reading that follows it in the same chamber. Only yes and no votes count. A member who was absent, excused or abstained on either vote has no pair for that measure, so it can be neither a reversal nor a paired vote.

**Votes recorded while excused.** The Legislature's roll calls mark some votes "yes, excused" or "no, excused": a yes or no entered for a member who was excused from the floor. The source roll-call data stores these as plain yes and no. They were identified from the Legislature's own roll calls (api.legmt.gov) and are treated like any other excused vote: 2,226 such votes on paired roll calls are left out, and the member has no pair for that measure. The list is in `excused-votes-2025.json`.

**Paired votes.** A member's paired votes are the pairs on which they voted yes or no both times. The reversal rate is total reversals divided by paired votes.

**Which votes are paired.** Each third reading is paired with the most recent second reading of the same measure in the same chamber. Some measures have more than one second reading in a chamber (a bill rereferred to a committee after second reading and amended there comes back to second reading); the earlier second reading is then not paired with anything. A third reading that failed, was reconsidered and was taken again is paired, both times, with the same second reading.

**Later votes on the same bill are included.** When a bill comes back from the other chamber with amendments, from the Governor with amendments, or from a conference committee, the chamber votes on it at second and third reading again. Those votes are paired the same way. Of the 2,298 pairs, 2,022 are on the bill itself, 245 are on amendments returned by the other chamber or the Governor, and 31 are on conference committee reports. The "Vote on" column says which; it is inferred from the motion and the bill's chamber of origin, and cannot tell the other chamber's amendments from the Governor's.

**What is never paired.** Committee votes, floor amendments, cloture, reconsideration, indefinite postponement, rereferral and motions to take a bill from committee. Of the 5,564 floor votes in the session, 4,992 were passage votes (second or third readings), 292 were floor amendments and 280 were other motions.

**Passed.** "Third reading passed" means the third reading vote in that chamber passed. It does not mean the bill became law.

**Floor amendments between the two votes.** In Montana a bill is amended on the floor at second reading, before the second reading vote, and cannot be amended at third reading. So an amendment adopted on the floor between a second reading and the third reading paired with it is rare by construction: 0 of the 8,535 reversals followed one. 487 reversals were on a second reading whose motion was "as amended", meaning the bill had been amended on the floor just before that vote; both votes in such a pair were on the amended text.

**Ranks.** Members are ranked by total reversals within their chamber and within their chamber and party, 1 being the most. Members with the same total share a rank. A member with no paired votes has no rank.

**Readings are inferred from motion text and vote order.** The source roll-call data does not say whether a vote was on the floor or in committee, or which reading it was. Floor votes are told from committee votes by the number of members recorded (at least 90 in the House, 45 in the Senate). Within one bill in one chamber, floor passage votes ("Do Pass", "Do Concur", "Do Adopt" and their "As Amended" and "Do Not" forms) are put in order by date and roll-call number, and read as second reading, then third reading, with these exceptions, each of which sends the bill back to second reading: an "As Amended" motion; a floor amendment voted on a later day than the last second reading; a "Do Not" motion; a vote followed at once by a motion to indefinitely postpone; and a passage vote followed more closely by another of the same kind than it followed the last one (second reading, rereferral, second reading again, third reading). A failed third reading that was reconsidered is followed by another third reading; when a third reading is taken again, only the last one is paired, so each second reading is compared once (6 earlier third readings are left out this way). Five House third readings on 7 March 2025 carry the motion "Unknown" in the source and are treated as passage votes.

**How the inference was checked.** The Legislature's own bill-status history (bills.legmt.gov) names the reading of each vote. For the 2025 session, the pairs produced by the rules above were compared with the pairs that history gives: every one of the history's pairs is reproduced, apart from the earlier third readings that were taken again. This dataset has 11 more pairs, where the roll call exists in the source data but the status history does not attach it to a second or third reading: SJ 25 (House, 2025-04-24 and 2025-04-25); HB 792 (House, 2025-03-05 and 2025-03-07); SB 288 (House, 2025-03-29 and 2025-03-31); SB 27 (House, 2025-03-26 and 2025-04-11); HB 84 (Senate, 2025-04-10 and 2025-04-11); HB 82 (Senate, 2025-02-14 and 2025-02-27); SB 174 (Senate, 2025-02-13 and 2025-02-14); SB 144 (Senate, 2025-02-03 and 2025-02-04); SB 449 (Senate, 2025-04-14 and 2025-04-15); SB 178 (Senate, 2025-02-13 and 2025-02-14); HB 64 (Senate, 2025-02-14 and 2025-02-15). They are counted here and carry a note.

**Check against published counts.** Three House members published their own counts from the official records. Those counts are reproduced exactly when ours are made the same way: only pairs the status history lists, votes on "Do Not" motions compared as recorded, and the plain meaning of "passed" (the third reading passed in the House). The counts in this dataset differ from the published ones by the pairs the status history omits and by the "Do Not" pairs described below.

| Member | Figure | Published | Ours, counted the same way | Ours, in this dataset | Match |
| --- | --- | ---: | ---: | ---: | --- |
| Jodee Etchart | total reversals | 43 | 43 | 43 | yes |
| Jodee Etchart | yes to no | 31 | 31 | 32 | yes |
| Jodee Etchart | no to yes | 12 | 12 | 11 | yes |
| Jodee Etchart | yes to no where the third reading passed | 29 | 29 | 30 | yes |
| Nelly Nicol | total reversals | 72 | 72 | 72 | yes |
| Nelly Nicol | yes to no where the third reading passed | 50 | 50 | 50 | yes |
| Katie Zolnikov | total reversals | 62 | 62 | 62 | yes |
| Katie Zolnikov | yes to no where the third reading passed | 40 | 40 | 41 | yes |

**"Do Not" motions.** A second reading is occasionally taken on a "Do Not" motion. On "Do Not Pass" a yes is a vote against the measure, so the member's position is compared, not the button pressed: a no on "Do Not Pass" followed by a yes on third reading is two votes for the bill and is not a reversal, while a yes followed by a yes is one. The "Second reading vote" column shows the vote as recorded, and the row carries a note. "Do Not Concur" is different: it asks whether to reject the other chamber's amendments and go to conference, which is not the question third reading asks, so such a pair is listed in the paired-votes file with a note but is not compared and counts toward nobody's paired votes. These pairs are affected: HB 907 (House, "Do Not Pass"), HB 726 (House, "Do Not Concur"). A count made by comparing the recorded votes directly will differ on them.

**Every kind of measure is included.** Study resolutions, joint resolutions and minor bills count the same as major ones. No vote is weighted by importance.

**Members with a note.** These rows carry a note in the members file. Members who served part of the session are included; their counts rest on fewer votes.

- Terry Nelson (House district 87): Partial session: recorded votes from 2025-03-17 to 2025-04-30. The district was also represented by Ron Marshall.
- Ron Marshall (House district 87): Partial session: recorded votes from 2025-01-09 to 2025-03-03. The district was also represented by Terry Nelson.
- Katie Fire Thunder (House district 59): No recorded votes in the session.
- Mark Reinschmidt (House district 75): No recorded votes in the session.
- Stacy Zinn (House district 52): No recorded votes in the session.

Shared terms are defined in [METHODS.md](../METHODS.md).

## Sources

- Roll-call votes, bills and member records for the 2025 session come from [Open States](https://open.pluralpolicy.com/), which collects them from the Montana Legislature's public records. Open States publishes its data under a public domain dedication and asks for, but does not require, attribution. Nothing here is affiliated with or endorsed by Open States or Plural.
- The underlying roll calls are public records of the Montana Legislature, published at [legmt.gov](https://legmt.gov) and [bills.legmt.gov](https://bills.legmt.gov). The bill-status history there was used to check the reading inference; it is not the source of any vote in these files.

Every row has a source link to the Open States page for each of its two votes.

## Limits

- A reversal count does not say why a vote changed, and a low or high count is not a measure of consistency or integrity.
- The reading labels are inferred. They matched the official status history for 2025, but an unusual sequence of votes on a bill in another session could be paired wrongly.
- The source has dates but no times. Two votes on the same bill on the same day are ordered by roll-call number. On the first day of floor votes in 2025 that number runs backwards for one unanimous Senate bill (SB 59), which changes no count.
- The figures are only as complete as the source roll calls. A vote missing from the source is missing here.
- A voice vote, or a third reading with no recorded roll call, cannot be paired.
- Party is the party recorded for the member for the 2025 session.
- The files are a snapshot as of the generated date and do not update on their own.

## Corrections

Corrections are welcome: open an issue with a source.
