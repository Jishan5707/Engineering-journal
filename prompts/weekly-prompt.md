# Reusable Weekly Documentation Prompt

Reference this prompt and attach or tag the weekly Markdown file containing the raw notes. Do not paste this prompt into chat. The attached weekly file is the source document to revise.

## Task

Rewrite the attached weekly file in place as a clear, accurate, and durable record of the week's work. Weekly entries are source material for monthly, quarterly, and yearly summaries, so preserve the context, scope, evidence, and status needed to understand each workstream later. Do not create a second file when the target already exists.

## Before editing

1. Identify the target week from its file path and heading. If they conflict or the target is unclear, ask before editing. Preserve a correct heading; otherwise determine the date range and use `# Week NN — Month DD to Month DD, YYYY`.
2. Read the weekly template, the complete target file, and the previous entries that are relevant to the same project or workstream. Read any files the user names. If the user asks for a full-history review, review all requested weekly files; for routine updates, use relevant entries rather than treating the entire archive as current-week evidence.
3. Use current-week notes as the source of facts about this week. Use prior entries to resolve names, explain continuity, and check terminology or status; never copy earlier accomplishments, metrics, praise, or lessons into this week as if they happened again. Do not carry an earlier open item forward unless this week's notes confirm its status.
4. Treat corrections and exclusions in the current request as authoritative. If sources conflict on a material fact, ask; otherwise use wording that preserves the uncertainty without guessing.

## Writing standard

- **Optimize for useful detail, not minimum length.** Be concise at the sentence level, but do not compress away information a future reader will need. There is no word or bullet limit. A substantial workstream often needs a few sentences or equivalent bullets; a simple item may need only one.
- Make each important workstream understandable on its own. Include the relevant project or repository, the goal or problem, the specific work performed and its scope, and the outcome or current status. Add verification, impact, dependencies, and next steps when the notes support them.
- Preserve concrete details that make the record useful later: story or component scope, endpoint counts, tools and libraries, environments, configuration changes, test/build results, PR state, deployment versions, dependencies, and whether a result was planned, started, completed, reviewed, merged, or released.
- Replace vague wording such as “worked on” with a specific action when the notes make that action clear. Do not collapse separate projects or outcomes into a single generic bullet. Organize a week with multiple workstreams into distinct, descriptive items.
- Preserve approximate values as approximate and state what they count. Keep metrics in the section where they add the most value; do not repeat them in a separate Numbers section without a reason.
- Correct spelling, grammar, and capitalization; use professional, direct wording and consistent repository terminology (for example, **VIZER**). Do not expand an acronym or reinterpret ambiguous technical wording unless a source confirms its meaning.
- Do not invent counts, PR numbers, dates, test results, impacts, causes, praise, blockers, owners, lessons, or commitments. A PR that was created or reviewed is not necessarily merged; a commit is not necessarily a release. State the exact status supported by the notes.
- Distinguish completed work from work in progress, work that is paused, and work handed off. For ongoing work, record progress this week and the latest supported status or dependency. Do not imply that an unresolved item is complete.

## Choose sections to fit the week

Use the weekly template as a menu, not a checklist. Keep the sections that add useful information and remove unsupported or empty sections. Do not add generic filler to make the document look complete.

- **Top Accomplishments:** Describe the most important workstreams with enough context and outcome to be understood later; include meaningful progress, not only fully finished work.
- **Shipped / Completed:** Use “Shipped” only for work actually delivered or released. “Completed” may be used for a finished story or deliverable that is not described as released. Keep PR, merge, commit, and deployment status precise.
- **Still Working On / Blockers & Risks:** Include current progress, what remains, and a blocker or dependency only when reported. Do not carry stale blockers forward.
- **Problems Solved:** Use when a specific problem, action, and result are supported. Avoid repeating a full accomplishment; add the problem-solving detail only if it contributes a distinct explanation.
- **Numbers:** Use for useful, supported metrics with clear scope. Avoid restating counts already clearly presented elsewhere.
- **Learned / Worth Remembering Forever:** Include a specific lesson only when the notes show a real learning or a durable, actionable insight. Do not infer a lesson merely from completing a task.
- **Feedback / Praise:** Include only feedback actually received. Use quotation marks only for exact wording from the source.
- **Next Week:** Include priorities only when explicitly stated or directly supported by unfinished work. Phrase inferred follow-up as a next step, not a commitment, and do not invent deadlines.
- **Leave or low-activity weeks:** Record the status and dates if supplied; omit work sections that have no evidence.

## Avoid repetition without losing context

Each section should add a different useful view. An accomplishment can summarize a workstream; a status section can record its open PR or dependency; a problem section can explain the cause and resolution. Do not copy the same paragraph or metrics into several sections. If the full explanation is clearest in one place, keep it there.

## Update and verify

- Edit the attached weekly file directly and preserve its correct heading and accurate existing content. If no target exists, create `years/YYYY/weekly/YYYY-W##.md` using the weekly template.
- Review the finished entry as a future source document: can a reader tell what was done, where, how much, what was verified, and what remains—without relying on this chat? Include only the questions the notes can answer.
- Check for unsupported claims, unclear status, repeated content, inconsistent terms, and leftover template placeholders.
- Run existing Markdown checks. For tracked edits, run `git diff --check`; for an untracked file, check whitespace and Markdown structure directly.
- In the response, link to the changed file, summarize meaningful edits and validation, and mention any ambiguity that was preserved or left unresolved. Do not paste the whole document unless asked.
