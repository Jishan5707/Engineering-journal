# Reusable Quarterly Documentation Prompt

When using this prompt, reference this file and attach or tag the monthly summaries for the quarter. You do not need to paste this prompt into chat. Attach weekly files as well when a monthly summary is missing or when you want a detail, date, handoff, or status verified against its original notes.

## Task

Create or update the quarterly summary for the quarter identified in the request and source files. Edit `years/YYYY/quarterly/YYYY-Q#.md` directly. If the quarter or year cannot be determined confidently, ask before editing.

## Source review

1. Read `templates/quarterly-template.md`, the target quarterly file if it exists, all attached monthly summaries, and the previous quarter's summary for style and continuity.
2. Confirm the quarter's calendar months and target period: Q1 is January–March, Q2 April–June, Q3 July–September, and Q4 October–December. Check `years/YYYY/monthly/` for each monthly summary and `years/YYYY/weekly/` for its weekly source files. If a monthly summary is missing, look for its weekly source files. Use weekly files to fill gaps or verify timing, status, counts, and details; do not assume an absent month had no work.
3. Use current-quarter monthly summaries as the main record of outcomes and weekly files as supporting evidence. If a monthly summary and its weekly source differ on when work happened or whether it was completed, inspect the weekly record and resolve the timeline without double-counting. Attribute completion to the week in which the source says the work was completed; a later monthly summary must not move that completion into an earlier month. Treat explicit corrections in the current request as authoritative. Ask if a material conflict cannot be reconciled.
4. Read prior-quarter documents for format, recurring themes, and the last known cumulative metrics only. Do not present prior-quarter work as a new accomplishment for this quarter.
5. Account for weekly files that span month or quarter boundaries. Include only work attributable to the target quarter and apply any date exclusions stated by the user.

## Writing rules

- Write a concise, evidence-based quarterly story, not a month-by-month or week-by-week transcript. Group related work into a few high-impact themes and avoid repeating the same result in multiple sections.
- Distinguish work that was planned, started, completed, paused, handed off, or still pending. Attribute completion to the period supported by the weekly record.
- Do not invent metrics, impacts, scope decisions, proof, feedback, quotations, owners, risks, or goals. Include exact quotes only when provided in the source files.
- Separate quarter-only results from cumulative measures such as PRs closed to date. Do not add cumulative values across months or treat a previous quarter's checkpoint as this quarter's result. Include the metric's value and “as of” date only when the source provides them.
- Use the quarterly template as a guide, not a checklist. Keep sections only when supported by meaningful information; remove placeholder rows, empty sections, and claims that add no lasting value.
- For “My Best Work,” select the strongest supported achievements. Explain the problem, contribution, scope decision, result, and proof only where the source provides useful facts for those fields.
- Include “Where I Worked Beyond My Own Tasks,” feedback, or development areas only when the records support them. Do not manufacture feedback or weaknesses to complete the template.
- Keep open items current and evidence-based. Do not carry forward resolved issues. If the latest source does not establish an item's status, identify when it was last reported as pending or omit it.
- Include next-quarter goals only when they are explicitly supported by open work or user direction. Do not invent plans to fill three slots.
- Keep lessons durable, actionable, and specific to the quarter; use the previous quarter's “Worth Remembering” style where applicable, but do not copy lessons that are not relevant.

## If the quarter is not complete

- Label the document as **In progress** and state the latest date covered by the available source records.
- Summarize only recorded work through that date. Do not predict or imply results for future months.
- Treat a missing or empty monthly file as **not yet reported**, not as evidence that no work occurred. State the source coverage cutoff and update the summary when records for later months become available.
- Do not present quarter-end or next-quarter metrics, outcomes, or priorities as final. If a cumulative checkpoint is useful, label it as a prior-period baseline or an interim value with its actual date; otherwise omit it until quarter close.
- Omit next-quarter goals while the quarter is in progress unless the user specifically requests provisional goals.
- Leave the document ready to update when the remaining monthly and weekly records become available.

## Update and verify

- Preserve accurate content already in the target quarterly file and do not modify unrelated files.
- Check the result against the monthly summaries and consult weekly sources for chronology, completion status, and specific evidence.
- Review for missing months, cross-boundary dates, duplicate counting, stale open items, unsupported claims, inconsistent terminology, and leftover placeholders.
- Run existing Markdown checks. Run `git diff --check` for tracked changes; directly inspect a newly created untracked file for whitespace and Markdown issues.
- In the response, link to the quarterly file and summarize what changed, the source coverage, and validation. Do not paste the whole quarterly summary unless asked.
