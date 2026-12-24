# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is an Engineering Journal and career documentation system. It provides a structured, template-driven way to record and synthesize professional work by week, month, quarter, and year. It is used for performance reviews, promotion discussions, résumé updates, and interview preparation.

## Common Commands

- **Compile a Monthly Summary:** Use the Journal Compiler Agent in Copilot Chat: `/ask @journal-compiler "Compile August 2026"` (or use the `agents` folder logic if the agent is active). This synthesizes weekly notes under `years/YYYY/weekly/` into `years/YYYY/monthly/YYYY-MM.md`.
- **Review Brag Document:** Open and update `career/brag-doc.md` for performance review preparation.
- **Weekly Raw Note Creation:** Use the weekly template at `templates/weekly-template.md` as a guide when creating new entries under `years/YYYY/weekly/`.

## High-Level Architecture

The repository is organized hierarchically by time period:

1.  **Weekly Records** (`years/YYYY/weekly/`): Raw, detailed logs of work performed. These are the primary source of truth.
2.  **Monthly Summaries** (`years/YYYY/monthly/`): Consolidated narratives that synthesize the week's raw notes. Adhere to `templates/monthly-template.md`.
3.  **Quarterly Reports** (`years/YYYY/quarterly/`): High-level summaries of three months. Adhere to `templates/quarterly-template.md`.
4.  **Yearly Summaries** (`years/YYYY/yearly/`): Comprehensive annual reviews. Adhere to `templates/yearly-template.md`.

Key cross-cutting conventions:
- **Naming Conventions:** ISO formatting (`2026-W45.md`, `2026-11.md`, `2026-Q4.md`, `2026.md`).
- **Source of Truth:** Weekly files are the primary source. Monthly, quarterly, and yearly summaries must not contradict or invent facts not supported by the weekly source.
- **Synthesis Direction:** Information flows upward (Weekly → Monthly → Quarterly → Yearly). Do not imply earlier work happened differently based on later summaries.

## Agent Instructions

If the **Journal Compiler Agent** (`/.github/agents/journal-compiler.agent.md`) is active, it will automatically follow these rules when asked to compile summaries. It is designed to read weekly notes, apply the synthesis logic from `prompts/monthly-prompt.md`, and output files matching `templates/monthly-template.md`.
