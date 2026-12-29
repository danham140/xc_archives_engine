# Evaluation protocol

Start with 10–20 authorized documents if available. Include clean tables, damaged text, missing fields, ambiguous names, duplicate reports and conflicting times. This is a pilot sample. Report counts and avoid broad accuracy claims.

Group by meet and keep reprints and corrections together. Reserve roughly one quarter of groups for final testing before prompt development. If there is only one meet, use it for development and obtain another before claiming generalization.

Label each source independently of model predictions. Record document version, row or page, raw values, expected normalized fields, supporting span, expected abstentions, proposed identity outcome and conflict group. Keep the adjudicated historical answer separate from transcription. Recheck difficult cases against originals and mark unresolved labels explicitly.

Compare deterministic parsing and model extraction on the same input. Keep OCR changes in separate experiments. Match predicted rows one-to-one by document and annotated locator. Extra duplicates count as false positives. Missing rows count as false negatives.

| Measure | Calculation |
|---|---|
| Field accuracy | Correct normalized values divided by labeled fields, counting missed known values as errors |
| Row precision and recall | Correct complete rows divided by predicted rows and by expected rows respectively |
| Evidence support | Claims supported at the cited location divided by all emitted claims |
| Conflict recall | Detected labeled conflicts divided by known conflicts |
| False merges | Incorrect accepted links divided by all accepted links |
| Review burden | Flagged rows divided by processed rows, plus minutes per document |

Report empty denominators as unavailable. Track abstentions separately. For each run save code revision, dataset version, split, parser, model ID, prompt version, settings, retries, tokens, cost, elapsed time and errors. Compare development results before freezing one configuration for held-out testing. Keep held-out answers inaccessible to extraction.

Release checks require evidence for every published result, no duplicate approved performances on replay and no automatic resolution of disputed identities. Record failures even when aggregate scores improve.

## Workflow evaluation

Run the [development cases](acceptance-cases.md) separately from held-out historical evaluation. Report unsupported inferences, incorrect negative conclusions and duplicate performances after replay. Track the proportion of searches with measured minutes. Compute additions per hour only for rows with measured positive duration and known counts, using the same rows for numerator and denominator. Separate individual, team and new season athlete counts. Credit additions once to the discovery source. A corroboration can improve confidence without adding rows.
