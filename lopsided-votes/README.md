# Lopsided votes — Montana Legislature, 2025 session

Floor votes of the 2025 Montana Legislature where only one, two or three members were on the losing side, and who those members were. 154 members, 917 such votes, 1,639 losing-side votes cast on them.

The 917 counts every kind of floor vote. 418 of them are final votes (third readings and their later equivalents), and 326 of those had only one or two members on the losing side. The tables below give each of these by chamber.

**Being on the losing side of a lopsided vote does not say why.** A member may hold a view few colleagues share, represent a district with a particular interest, object to one provision, be making a point, or have pressed the wrong button. Nothing in these files tells those apart, and a high or low count is not a measure of judgement, independence or effectiveness.

Generated 23 December 2026.

## Files

| File | Contents |
| --- | --- |
| `lopsided-votes-2025-members.csv` | One row per member: party, chamber, district, times alone on the losing side, one of two, one of three, total, rank in chamber; then the same count over final votes only, split by how the member voted on the second reading; notes |
| `lopsided-votes-2025-votes.csv` | One row per lopsided vote: chamber, bill, title, date, motion, inferred label, reading and what the vote was on, whether it is a final vote, tally, losing side, who was on it, the paired second reading's date and tally, source link |
| `lopsided-votes-2025-losing-side-votes.csv` | One row per member per lopsided vote they were on the losing side of, with the path for final votes |
| `lopsided-votes-2025.json` | All three tables plus chamber totals and the totals by party |
| `lopsided-votes-2025.pdf` | Chamber totals, then members by chamber, most often on the losing side first |
| `excused-votes-2025.json` | The yes and no votes the Legislature recorded while the member was excused, by roll-call number (see Votes recorded while excused) |

All floor votes:

| Chamber | Floor votes | Unanimous | Tied | Lopsided | One on the losing side | Two | Three | Bills with a lopsided vote |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| House | 2,755 | 611 | 12 | 430 | 212 | 131 | 87 | 294 |
| Senate | 2,807 | 577 | 31 | 487 | 194 | 169 | 124 | 341 |

Final votes only, with the losing-side votes on them split by path:

| Chamber | Final votes | Lopsided | One on the losing side | Two | Three | Switched | Held, small losing side | Held, larger losing side | No pair |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| House | 1,185 | 193 | 94 | 63 | 36 | 142 | 132 | 52 | 2 |
| Senate | 1,113 | 225 | 85 | 84 | 56 | 148 | 153 | 112 | 8 |

Losing-side votes on lopsided votes, by the member's party:

| Chamber | Party | Alone | One of two | One of three | Total |
| --- | --- | ---: | ---: | ---: | ---: |
| House | Democratic | 101 | 131 | 114 | 346 |
| House | Republican | 111 | 131 | 147 | 389 |
| Senate | Democratic | 45 | 102 | 128 | 275 |
| Senate | Republican | 149 | 236 | 244 | 629 |

## How it's counted

**Floor vote.** A vote with at least 90 House members or at least 45 Senate members voting yes or no. Smaller votes are committee votes and are not counted.

**Losing side.** Whichever of yes and no has fewer votes. A tied vote and a unanimous vote have no losing side and are skipped. Members who were absent, excused or abstained are on neither side.

**Lopsided vote.** A floor vote whose losing side has one, two or three members.

**Every floor vote counts in the first set of columns.** Second readings, third readings, votes on returned amendments and conference reports, floor amendments and other motions are all floor votes. The "Label" column gives the inferred kind of each vote, so they can be filtered. For a vote that is part of a second and third reading pair, the "Reading" column says which of the two it is and the "Vote on" column says what the chamber was voting on: the bill, returned amendments (the other chamber's or the Governor's changes) or a conference committee report. Both are blank for other floor votes. The label follows [METHODS.md](../METHODS.md): a chamber's first passage vote on a bill is labelled second reading, the next third reading, and later ones "passage vote".

**Votes recorded while excused.** The Legislature's roll calls mark some votes "yes, excused" or "no, excused": a yes or no entered for a member who was excused from the floor. The source roll-call data stores these as plain yes and no, and they are counted here as recorded. 6 of the 1,639 losing-side votes are of this kind; the losing-side-votes file marks each one in the "Recorded while excused" column. The Legislature's full list for the session is in `excused-votes-2025.json`. The [vote-reversals](../vote-reversals/) dataset leaves such votes out; this one does not, except when reading a member's second reading vote for the path (below).

**Final votes.** The second set of columns counts only final floor votes: the third reading of each second and third reading pair, whether on the bill, on amendments returned by the other chamber or the Governor, or on a conference committee report. The pairs are the ones the [vote-reversals](../vote-reversals/) dataset uses, and its README describes the pairing rules. Second readings, floor amendments and other motions are left out, and a third reading that was taken again counts once. The "Final vote" column in the votes file says which votes these are. It is not the same as the "Label" column: a second reading on returned amendments is labelled "passage vote" but is not a final vote.

**Path.** For each losing-side vote on a lopsided final vote, the path says how the member had voted on the second reading paired with it:

- **Switched**: the member was with the winning side on the second reading.
- **Held, small losing side**: the member was on the losing side of the second reading too, and that losing side had three members or fewer.
- **Held, larger losing side**: the member was on the losing side of the second reading too, and that losing side had more than three members.
- **No pair**: the final vote has no paired second reading, the second reading was tied, or the member did not vote yes or no on it. A yes or no recorded on the second reading while the member was excused counts as not voting, as it does in vote-reversals.

The four always add up to the member's total over final votes.

**Ranks.** Members are ranked within their chamber, 1 being the most often on the losing side; members with the same count share a rank. Over final votes there is a second rank by switched votes.

**One row per member.** Votes are counted by member record, one per member for the session. Members who served part of the session are included; their counts rest on fewer votes.

**Every kind of measure is included.** Study resolutions, joint resolutions and minor bills count the same as major ones. No vote is weighted by importance.

**Members with a note.**

- Katie Fire Thunder (House district 59): No floor vote in the session records this member.
- Mark Reinschmidt (House district 75): No floor vote in the session records this member.
- Stacy Zinn (House district 52): No floor vote in the session records this member.

Shared terms are defined in [METHODS.md](../METHODS.md).

## Sources

- Roll-call votes, bills and member records for the 2025 session come from [Open States](https://open.pluralpolicy.com/), which collects them from the Montana Legislature's public records. Open States publishes its data under a public domain dedication and asks for, but does not require, attribution. Nothing here is affiliated with or endorsed by Open States or Plural.
- The underlying roll calls are public records of the Montana Legislature, published at [legmt.gov](https://legmt.gov) and [bills.legmt.gov](https://bills.legmt.gov). The Legislature's own roll calls (api.legmt.gov) were used to identify votes recorded while a member was excused.

Every vote has a source link to its Open States page.

## Limits

- A count of lone or near-lone votes does not say why the member voted that way.
- Whether a vote was on the floor, and which reading it was, is inferred; the source data does not state it. A floor vote with many members absent could fall below the floor threshold and be missed.
- The pairing of second and third readings is inferred from motion text and vote order. It matched the Legislature's bill-status history for 2025, but an unusual sequence of votes could be paired wrongly.
- The figures are only as complete as the source roll calls. A voice vote has no roll call and is not here.
- Party is the party recorded for the member for the 2025 session.
- The files are a snapshot as of the generated date and do not update on their own.

## Corrections

Corrections are welcome: open an issue with a source.
