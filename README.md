# Montana Common Sense

Public data about Montana government, published as a public service. Everything here is compiled from public records; each dataset names its sources.

## Datasets

| Folder | What it is |
| --- | --- |
| [years-of-service](years-of-service/) | How long each member of the Montana Legislature has served, across both chambers |
| [party-line-votes](party-line-votes/) | How often each member of the 2025 Legislature voted with their own party when the two parties' majorities disagreed |
| [vote-reversals](vote-reversals/) | How often each member of the 2025 Legislature voted one way on a measure's second reading and the other way on its third reading |
| [lopsided-votes](lopsided-votes/) | The 2025 floor votes where only one, two or three members were on the losing side, and who those members were |
| [bill-party-splits](bill-party-splits/) | The final vote in each chamber on 29 selected 2025 bills, by party, and whether each became law |
| [precinct-results](precinct-results/) | Votes for every candidate and ballot question in every Montana precinct, primary and general elections, 2010 to 2026 |

Each dataset comes as CSV, JSON and PDF (precinct-results, at 487,429 rows, is CSV only), with a README that says what it is, how it is counted, where it comes from and what its limits are. Terms used across datasets are defined in [METHODS.md](METHODS.md). Additions and corrections are listed in [CHANGELOG.md](CHANGELOG.md).

Corrections are welcome: open an issue with a source.  PRs welcome too if you want to add to it, but realize that I've got a day job so it may take me some time to process your PR.

## Licence

The data and documents in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may copy, share and adapt them for any purpose, as long as you give credit. Suggested credit: "Montana Common Sense, github.com/gleman17/montana-common-sense".
