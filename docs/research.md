# Research rules for review

The [season playbook](season-playbook.md) captures the current Cleveland process. The [workbook mapping](workbook-map.md) defines the proposed engine boundary.

## Existing Cleveland rules

Grade sources A for official results, B for established databases, C for contemporary reporting and school records, D for retrospective or secondary accounts. Grade describes the source. Verify each claim against its actual support. Use Verified for supported rows, Incomplete for missing required fields and Conflict for credible disagreement. Keep alternatives and a resolution note.

Preserve time_display and time_seconds at source precision. Distinguish incomplete team scores, forfeits and individual statuses. Keep individual races separate from dual decisions. Describe rankings as recorded results within available coverage unless completeness is established.

## Proposed pilot policy

The following review behavior and internal time representation are design proposals.

## Evidence and decisions

Preserve a source version with digest, publisher, publication date, retrieval date and stable locator. Keep raw spelling, time text, precision, units and page or row alongside normalized fields. Use integer milliseconds only when lossless. Preserve finer precision as decimal seconds. Missing values remain unknown. DNF and DNS are statuses and never rank as times.

A claim describes what one source reports. A proposed identity link is a separate assertion. A reviewer decision records actor, timestamp, rationale, supporting claim IDs and any superseded decision. A verified performance is the current approved interpretation. Keep rejected alternatives visible.

Never merge on name alone. Compare race, school, season and roster context. Defer ambiguous links. Count reprints as one evidence family. Flag conflicting values for review. A new contradictory claim flags an existing approval for reconsideration. In this pilot the last approved value stays visible with a dispute flag until superseded.

Compare only matching course configuration, distance and category. Share ranks for ties. Preserve the printed precision. Keep three miles separate from 5 km.

## Decisions for the coach

- Which season and course have both original results and independently checked records?
- When is a single official result sufficient? How are later corrections authenticated?
- What school aliases, course changes, timing precision and tie rules apply?
- Which fields can be shared publicly, processed externally or retained privately?

## Source inventory

Use the header in source-register.csv in a private location. Record permissions separately for storage, model processing and redistribution. Treat unknown permissions as pending. Minimize athlete identifiers and exclude unrelated personal details. Use synthetic examples in public demos.

