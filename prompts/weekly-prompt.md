# Reusable Weekly Documentation Prompt

When using this prompt, reference this file and attach or tag the weekly Markdown file that contains the raw notes. Do not paste this prompt into the chat or fill in a separate form. The attached weekly file is the source document to revise.

## Task

Rewrite the attached weekly file in place, using its raw work notes to create a clear, durable record of the week's work. Weekly entries are the source material for later monthly, quarterly, and yearly summaries, so preserve the context and evidence needed to understand each important workstream later. Do not create a second weekly file when the attached target file is already in the repository.

Before editing:

1. Identify the target week from the attached file's path and heading. If these conflict or do not identify the week clearly, ask before editing. Preserve a correct existing heading; otherwise determine the date range and use `# Week NN — Month DD to Month DD, YYYY`.
2. Read `templates/weekly-template.md`, the entire attached weekly file, and the closest relevant previous weekly document(s). If the user names or attaches reference weeks, use those as well.
3. Treat explicit corrections and exclusions in the current request as authoritative. Treat the attached file's raw notes as the source for this week's work. Use previous weeks to clarify terminology and continuity, not to attribute earlier work to this week.

## Writing rules

- **Prefer complete, self-contained documentation over minimum length.** Write concisely, but do not compress away useful context or evidence just to make the entry shorter. There is no fixed word or bullet limit; let the amount of supported work determine the detail.
- For each meaningful workstream, include the relevant project or repository, what needed to be done, what the user did and its scope, and the result or current status. Include verification, impact, dependencies, and next steps when the notes provide them. A reader should be able to understand the work later without needing the original chat.
- Preserve useful specifics such as story counts, endpoint or component scope, tools, environments, test/build outcomes, PR state, and cross-team dependencies. Keep separate workstreams distinct; do not reduce several tasks to a vague statement like “worked on automation.”
- Preserve the meaning and factual details in the supplied notes. Correct spelling, grammar, capitalization, and phrasing; use clear, professional, action-oriented language.
- Keep names and terms consistent with the source files (for example, **VIZER**). When a current-week note is ambiguous, check references before choosing a term. If current and reference sources conflict and the current request does not resolve it, ask rather than silently changing a fact.
- Emphasize completed work, meaningful progress, impact, and measurable outcomes. Remove filler and routine activity, but retain technical or process details that explain the work, its scope, or why it matters.
- Do not invent PR numbers, counts, dates, technical results, praise, blockers, causes, or commitments. Include a direct quote only if the exact quote is provided.
- Distinguish completed work from work in progress, work that is paused, and work handed off. Do not describe a plan or discussion as a completed result.
- Use headings to add distinct information, not to repeat the same account. For example, an accomplishment may summarize the outcome while a work-in-progress section records its current PR status or dependency. Do not restate a full accomplishment in “Shipped,” “Problems Solved,” or “Numbers” unless that section adds useful evidence or a different perspective.
- Use the weekly template as a guide, not a requirement to keep every heading. Include each section supported by meaningful information; remove unused placeholders and empty or generic sections.
- Only include a metric when it is supported by the notes or can be calculated unambiguously. Preserve whether a number is approximate and make clear what it counts. Keep feedback, blockers, and next-week priorities only when actual information supports them.
- Include a “Worth Remembering Forever” item only when there is a specific, durable and actionable lesson. Do not add a generic lesson just to fill the section.
- If an ambiguity would materially change the record, ask a concise clarifying question before editing. Otherwise, use neutral wording that does not assume missing facts.

## Update and verify

- Edit the attached weekly file directly, preserving its correct date heading. If it is not present in the workspace, create the matching `years/YYYY/weekly/YYYY-W##.md` file using the weekly template.
- Preserve unrelated files and existing user content that remains accurate.
- Review the finished document for accuracy, consistent terminology, unnecessary repetition, and leftover placeholders.
- Run any existing Markdown checks. Run `git diff --check` for tracked edits; for a newly created untracked file, check the file directly for trailing whitespace and malformed Markdown.
- In the response, link to the changed file and briefly summarize the edits and validation. Do not paste the whole document unless asked.
