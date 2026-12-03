# Bill party splits — Montana Legislature, 2025 session

The final vote in each chamber on 29 selected bills from the 2025 Montana Legislature, with Democratic and Republican yes and no counts, whether the two parties' majorities were on opposite sides, and whether the bill became law.

The list comes from the Forward Montana 2025 scorecards plus additional bills selected by the publisher. It is not a neutral sample of the session.

Generated 2 December 2026.

## Files

| File | Contents |
| --- | --- |
| `bill-party-splits-2025.csv` | One row per bill per chamber: title, date, motion, vote type, each party's yes and no counts, whether the party majorities were opposed, result, whether the bill became law, final status, notes, source link |
| `bill-party-splits-2025.json` | One entry per bill with its House and Senate votes nested inside, each with a `source_url` |
| `bill-party-splits-2025.pdf` | The same table, one bill per block |

Of the 29 bills, 17 became law. 29 had a House vote and 25 had a Senate vote. The party majorities were opposed on 27 of the House votes and 22 of the Senate votes.

## How it's counted

**Final vote.** The last vote on the bill in that chamber that was not a procedural motion (floor amendments, cloture, reconsideration, tabling, taking from the table, rereferral). For a bill that failed on second reading, that second-reading vote is its final vote. For a bill that came back from the other chamber with amendments, the final vote is the later vote on those amendments or on a conference committee report.

**Party counts.** Yes and no votes only. Absences, excusals and abstentions are not counted.

**Party majorities opposed.** "Yes" when a majority of the Democrats voting and a majority of the Republicans voting were on opposite sides. If either party split evenly the answer is "No".

**Result.** Whether the motion passed or failed in that chamber, as recorded in the source.

**Became law.** "Yes" when the bill was assigned a chapter number or was signed into law. A bill can pass both chambers and still not become law, for example when it is vetoed. Where that happened, "Final status" shows the last recorded action. Resolutions do not become law; an adopted resolution is marked "Not a bill (resolution adopted)". "Final status" is the last action recorded for the bill in the source data.

**Vote types are inferred.** The source data carries no explicit vote type. The "Vote type" column is assigned by the application that produced these files; see [METHODS.md](../METHODS.md). Treat the labels as best effort.

**Bills with a vote in only one chamber.**

- HB 754: no recorded vote in the Senate. Final status: (H) Died in Process.
- HB 663: no recorded vote in the Senate. Final status: (S) Died in Standing Committee.
- HB 709: no recorded vote in the Senate. Final status: (H) Died in Process.
- HB 838: no recorded vote in the Senate. Final status: (H) Died in Process.

**Outcomes corrected from another source.**

- SB 437: Signed by the governor in March 2026, after the session ended. The source record stops at an earlier step. ([source](https://www.mtpr.org/montana-news/2026-03-26/gov-gianforte-signs-bill-defining-sex-as-binary-after-a-year-long-delay))

Shared terms are defined in [METHODS.md](../METHODS.md).

## Sources

- Roll-call votes, bill titles and bill status for the 2025 session come from [Open States](https://open.pluralpolicy.com/), which collects them from the Montana Legislature's public records. Open States publishes its data under a public domain dedication and asks for, but does not require, attribution. Nothing here is affiliated with or endorsed by Open States or Plural.
- The underlying records are public records of the Montana Legislature, published at [legmt.gov](https://legmt.gov) and [bills.legmt.gov](https://bills.legmt.gov).
- The list of bills draws on the scorecards Forward Montana published for the 2025 session. Forward Montana did not produce, review or endorse this dataset.

Every vote has a source link to its Open States vote page.

## Limits

- This is a chosen list, not a sample. It says nothing about how often the parties agreed or disagreed across the whole session; see [party-line-votes](../party-line-votes/) for that.
- One vote per chamber is shown. Earlier votes on the same bill, including committee votes and amendments, are not.
- Bill status in the source data stops at the end of the session's record. An outcome that changed later is only reflected where noted above.
- The files are a snapshot as of the generated date and do not update on their own.

## Corrections

Corrections are welcome: open an issue with a source.
