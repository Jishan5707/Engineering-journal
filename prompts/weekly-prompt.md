# Reusable Weekly Documentation Prompt

When using this prompt, reference this file and attach or tag the weekly Markdown file that contains the raw notes. Do not paste this prompt into the chat or fill in a separate form. The attached weekly file is the source document to revise.

## Task

Rewrite the attached weekly file in place, using its raw work notes to complete the week's documentation. Do not create a second weekly file when the attached target file is already in the repository.

Before editing:

1. Identify the target week from the attached file's path and heading. If these conflict or do not identify the week clearly, ask before editing. Preserve a correct existing heading; otherwise determine the date range and use `# Week NN — Month DD to Month DD, YYYY`.
2. Read `templates/weekly-template.md`, the entire attached weekly file, and the closest relevant previous weekly document(s). If the user names or attaches reference weeks, use those as well.
3. Treat explicit corrections and exclusions in the current request as authoritative. Treat the attached file's raw notes as the source for this week's work. Use previous weeks to clarify terminology and continuity, not to attribute earlier work to this week.

## Writing rules

- Preserve the meaning and factual details in the supplied notes. Correct spelling, grammar, capitalization, and phrasing; use concise, professional, action-oriented language.
- Keep names and terms consistent with the source files (for example, **VIZER**). When a current-week note is ambiguous, check references before choosing a term. If current and reference sources conflict and the current request does not resolve it, ask rather than silently changing a fact.
- Emphasize completed work, impact, and useful measurable outcomes. Keep enough detail to make the achievement understandable later, but remove filler, repetition, and routine activity that has no lasting value.
- Do not invent PR numbers, counts, dates, technical results, praise, blockers, causes, or commitments. Include a direct quote only if the exact quote is provided.
- Distinguish completed work from work in progress, work that is paused, and work handed off. Do not describe a plan or discussion as a completed result.
- Avoid repeating the same accomplishment in multiple sections unless the additional section contributes a different, useful detail.
- Use the weekly template as a guide, not a requirement to keep every heading. Include only sections supported by meaningful information. Remove unused placeholders and empty or generic sections.
- Only include a metric when it is supported by the notes or can be calculated unambiguously. Keep feedback, blockers, and next-week priorities only when actual information supports them.
- Include a “Worth Remembering Forever” item only when there is a specific, durable and actionable lesson. Do not add a generic lesson just to fill the section.
- If an ambiguity would materially change the record, ask a concise clarifying question before editing. Otherwise, use neutral wording that does not assume missing facts.

## Update and verify

- Edit the attached weekly file directly, preserving its correct date heading. If it is not present in the workspace, create the matching `years/YYYY/weekly/YYYY-W##.md` file using the weekly template.
- Preserve unrelated files and existing user content that remains accurate.
- Review the finished document for accuracy, consistent terminology, unnecessary repetition, and leftover placeholders.
- Run any existing Markdown checks. Run `git diff --check` for tracked edits; for a newly created untracked file, check the file directly for trailing whitespace and malformed Markdown.
- In the response, link to the changed file and briefly summarize the edits and validation. Do not paste the whole document unless asked.
