# Workbook compatibility and proposed data model

The audit links the source workbooks. The [header inventory](workbook-headers.json) records the field order read from the nine master data tabs and six tracker data tabs. It omits instructions, validation helpers, formulas and all data rows. Check for schema drift before importing.

## Master to engine

| Tab | Proposed mapping and safeguards |
|---|---|
| Sources | Preserve source_id and reliability. Attach immutable versions and precise locators. Distinguish publication, access and race dates. Track permission separately. |
| Import Queue | Preserve import_id, raw_text where permitted, review_status, duplicate_check and review_notes. Compare the single place field to the actual column heading before mapping it. |
| Athletes | Resolve athlete_id using aliases, season and supporting evidence. Keep printed name in the claim. Never merge on surname alone. |
| Meets and Courses | A meet_id can recur. Create an occurrence per season and event, then races by sex, division, level and heat where needed. Store course_id, version, published distance and unit. Unknown dates require provisional IDs. |
| Results | Preserve result_id. One performance per resolved athlete and race with many supporting claims. Keep overall_place, team_place and cleveland_runner_number distinct. Preserve result_status independently of verification_status. |
| Team Results | Record team, race, scoring contest and opponent when relevant. A single physical race may produce multiple dual decisions. A blank score is not zero. |
| Postseason | Link a championship appearance to the relevant result or team outcome. Preserve classification and level. Unmatched entries require review. Never count this index as additional finishes. |
| Seasons | Key by season. Keep classification, results_coverage, championship_coverage and confidence separate. Coverage changes require a reason. |
| Sex Validation | Derived diagnostic only. Flag missing athlete references and inconsistent classifications separately from mixed-source review. |

## Tracker to engine

| Tab | Grain and invariant |
|---|---|
| Seasons | One row per year. Mirror master results coverage by year. Never overwrite pass statuses while synchronizing coverage. |
| State audit | One check per season, race and class. Keep list size, raw URL, comparison and decision. Reconcile column D to Seasons F or G for that race. |
| Meet inventory | One expected meet per season, sex and division. Date basis, search status, list coverage, school evidence and printed cutoff are independent. |
| Roster leads | Candidate names and variants by season and team. Track evidence and next lead separately from confirmed athletes. |
| Search log | Append one event per season and source searched. Store scope, outcome, evidence, next action, credited additions and measured minutes. |
| Inventory | Dated derived counts by season. Include JV and incomplete rows, count distinct athlete IDs, reconcile championship levels and exclude duplicate Postseason rows. |

## Proposed import boundary

1. Read bounded snapshots and verify headers. Keep external IDs as strings. Quarantine duplicate IDs, missing references and unrecognized categories.
2. Preserve time_display literally. Parse minutes and seconds using decimal arithmetic and compare with time_seconds at published precision. For example, 18:42.3 maps to 1122.3 seconds. Reject a spreadsheet clock conversion for inspection. Never infer distance from time.
3. Store each assertion with its source version, locator, raw value and extraction run. Resolve duplicates across publications before approval. Distinguish a replay of the same version from a new corroborating source.
4. Record the reviewer, rationale, evidence and prior revision. Produce a dry-run diff grouped by target tab. Keep the master authoritative until an explicit migration decision.
5. A future approved writer must recheck the source revision and read back changed values. If master succeeds but tracker fails, record pending synchronization and retry only the missing step. Do not assume atomic writes across workbooks.
