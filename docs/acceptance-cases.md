# Acceptance cases derived from Cleveland research

These are synthetic development cases. They are not historical claims or a held-out benchmark. The audit identifies the motivating examples. Run each import twice and assert stable counts. Require evidence for every approved field.

| ID | Synthetic input | Required outcome |
|---|---|---|
| C1 | A search for R. Vale finds A. Vale and B. Vale. A later list gives A. Vale ninth without a time. | Keep three candidate identities separate. Preserve ninth and a null time. No inferred personal best. |
| C2 | A school wins a division, is sixth at the league meet and tenth in the league JV race. | Three distinct outcomes. A division title does not award a league title. |
| C3 | A newspaper lists School X inc. with no race date. A second report repeats it. | One team listing supported by two sources, no individual finishes, no numeric score, place or event date. |
| C4 | District prints 15 leaders, 30 advance. A full state list for one race contains no match. | District qualification remains unknown. Record no listed finisher for the checked race only. The other race remains unreviewed. |
| C5 | An archive header specifies year Y while winners and scores agree with year Y−1. | Hold the season assignment for review and preserve both interpretations. |
| C6 | A combined table includes two race categories. One row disagrees with the athlete reference. | Flag the mismatch separately. Do not relabel all rows or automatically change the identity. |
| C7 | Runner A clocks 18:50.01 and B clocks 18:55.04. Another runner is inserted ahead. | Recompute places. A remains 5.03 seconds faster than B. Do not suggest passing B. |
| C8 | Master says Partial. Tracker has prose in coverage and Checked for both state races. Rows are in different orders. | Propose a year-keyed coverage repair, preserve the note and both checks, and require review before writing. |
| C9 | One triangular race has two dual decisions. One individual time also appears in Postseason. | Count one individual performance, two dual outcomes and no implied overall place. |
| C10 | A blocked archive, a completed empty search and an untimed search share a season. | Preserve blocked reason, zero additions for the completed empty search and null minutes. No per-hour estimate. |

## First demonstration

Start with [the C3 fixture](../fixtures/incomplete-team.json). Stage the first clipping. Inspect the cited line and approve only the team listing. Import the second clipping and attach corroboration. Interrupt after approval, resume and verify one listing and two citations. Then use the [ranking correction fixture](../fixtures/example.json) to demonstrate how verified changes propagate.

Record row counts, unsupported fields, false merges, lost evidence and reviewer actions. A run fails if it invents a value, loses the original claim, duplicates a result or changes an unrelated race.
