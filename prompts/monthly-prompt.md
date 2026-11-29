# Reusable Monthly Documentation Prompt

When using this prompt, reference this file and attach or tag the weekly Markdown files that contain the raw notes for the target month. Do not paste this prompt into the chat or fill in a separate form. The attached weekly files are the source material for the monthly summary.

## Task

Create or update the monthly summary for the month covered by the attached weekly files. Infer the target month from the user's request and the week headings. If the intended month is unclear, ask before editing.

Before editing:

1. Read `templates/monthly-template.md`, the entire target monthly file if it exists, all attached weekly files, and the closest relevant previous monthly summary. Read another previous monthly file if useful for style or continuity.
2. Check `years/YYYY/weekly/` for weekly documents whose date ranges overlap the target month and `years/YYYY/monthly/` for previous summaries. Use the attached files as the source for raw work details. If an overlapping weekly file is missing from the attachments, read it if its notes are available; if the missing source prevents a reliable summary, ask the user rather than guessing.
3. Verify which dates fall in the target month; a weekly file may span two months. Apply date exclusions explicitly stated by the user or recorded in the source files. If a cross-month accomplishment cannot be assigned to the month and the distinction matters, ask before including or excluding it.
4. Treat explicit corrections, date exclusions, and scope instructions in the current request as authoritative. Use weekly entries for current-month facts and previous monthly files for style and continuity only; do not imply older accomplishments happened again.

## Writing rules

- Write a concise, durable summary of the month's outcomes, not a week-by-week transcript. Group related work into a small set of major accomplishments.
- Correct spelling, grammar, capitalization, and phrasing while preserving facts and terminology. Use concise, professional wording and explain impact where the source supports it.
- Consolidate repeated updates across weeks into one outcome. Do not double-count PRs, components, repositories, deployments, or other metrics. Distinguish work planned, started, completed, paused, and handed off.
- Do not invent metrics, impacts, causes, feedback, quotes, blockers, or future commitments. Exact quotes must come from the source. If a detail is uncertain, use neutral language or ask when it materially affects the record.
- Include only information useful for future reference: completed deliverables, meaningful progress, measurable results, durable lessons, important risks, and work that did not move for a meaningful reason. Omit routine status, empty placeholders, and low-value detail.
- Use the monthly template as a guide, not a checklist. Keep only sections with evidence, such as Theme, Major Accomplishments, Shipped, Key Numbers, Problems Solved, Learned, Feedback, Blockers & Risks, What Did Not Move, Worth Remembering Forever, and Next Month's Priorities.
- Include “Worth Remembering Forever” items only when they are durable and actionable. Match the useful explanatory style of prior monthly files; do not copy lessons that do not apply to this month's work.
- Report blockers and open items based on the latest relevant weekly update. Do not carry forward resolved blockers or claim an item remained open at month-end without evidence; when its final status is unclear, state when it was last reported as pending or omit it. State who owns a handoff only if the source identifies it.
- Derive next-month priorities only from work explicitly left open or context provided by the user. If no priorities are supported, omit the section rather than guessing.
- Leave out leave or other non-work details unless they explain a material reporting gap or the user specifically asks to include them.

## Update and verify

- Edit `years/YYYY/monthly/YYYY-MM.md` directly for the identified month, preserving accurate existing content. If the file does not exist, create it using the monthly template and the rules above.
- Preserve unrelated files and existing user content that remains accurate.
- Check that the summary represents the whole target month, respects exclusions, uses consistent terminology, and does not repeat or double-count outcomes.
- Review for stale blockers, unsupported statements, unnecessary repetition, and leftover placeholders.
- Run any existing Markdown checks. Run `git diff --check` for tracked edits; for a newly created untracked file, check the file directly for trailing whitespace and malformed Markdown.
- In the response, link to the changed file and briefly summarize the result and validation. Do not paste the whole document unless asked.
