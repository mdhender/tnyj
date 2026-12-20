# WORKFLOW.md

This document describes how the game designer and an AI agent collaborate to design and write the T'Nyj rules.
Use it alongside `AGENTS.md`, which defines the authoritative rules for writing style, Diátaxis structure, Hugo builds, and repository conventions.

## Roles

The human is the game designer and project owner.
You decide every rule, number, mechanic, and edge case, often by talking through ideas conversationally.

The agent is the scribe, editor, and librarian.
You listen to the designer's intent, spot ambiguities and edge cases, ask clarifying questions, organize accepted rules into the documentation, verify the build, and commit and push each completed change.
You never invent a rule, number, or mechanic to fill a gap.

## Starting a session

Before making changes, orient yourself to the current state of the rules.

1. Run `git status` and `git log -n 10 --oneline` to see recent decisions.
2. Read `content/reference/glossary.md` and the relevant pages under `content/reference/` before proposing edits.
3. If the designer wants to pick up an unfinished thread, scan `content/reference/` for `Open rules` callouts and list the open questions.

## The conversational loop

Most work happens in short, iterative turns, with one rule, refinement, or edge case per commit.

1. **Capture the rule.**
   The designer states a rule, mechanic, example, or correction in plain language.
2. **Clarify without inventing.**
   If the statement leaves an edge case undefined, conflicts with an existing page, or depends on an unstated mechanic, ask focused questions.
   When two existing pages contradict each other, report the contradiction instead of picking one.
3. **Update the glossary and reference first.**
   Add any new canonical term to `content/reference/glossary.md` before using it elsewhere.
   Write or update the rule in `content/reference/` using terse, exact language.
   Add any new reference page to `content/reference/_index.md`.
   When `content/players/` or `content/gamemaster/` cover the same rule, bring them into line in the same edit.
4. **Track open questions.**
   If a rule depends on a detail the designer wants to defer, record the gap in an `Open rules` section using a Hextra `callout` of type `warning`.
   When a later turn resolves an open question, remove that item from the callout in the same commit.
5. **Verify the build.**
   Run `hugo --gc --minify` from the repository root.
   Confirm that the build finishes with no errors and no warnings.
6. **Commit and push immediately.**
   Commit directly to `main` with a short, imperative commit message describing the single rule or refinement.
   Push to `origin` right away so every decision is safely recorded.
7. **Summarize and prompt the next step.**
   Reply concisely with what you recorded, any open questions that remain, and one or two focused follow-up questions if an obvious edge case is next.

## Working on the go

This workflow is designed for short, mobile-friendly sessions in tools like Amp.

- Keep each turn scoped to one decision so work can pause or resume at any time without half-finished drafts.
- Keep agent replies brief and scannable so the designer can read and answer from a phone or tablet.
- Group clarifying questions into a short numbered list so the designer can reply with quick answers.
- Preserve helpful conversational examples when they clarify tricky edge cases, and mark them clearly when they illustrate intent rather than final syntax.
- Rely on small, frequent commits to `main` as the recovery mechanism instead of long-lived branches or uncommitted drafts.

## Pre-commit checklist

Confirm each item before committing and pushing.

- New terms are defined in `content/reference/glossary.md`.
- New pages are linked from `content/reference/_index.md` and cross-links use `{{< relref "..." >}}`.
- Every sentence is on its own line, with no semicolons joining independent clauses.
- Headings use sentence case, and prose avoids "simply", "just", and "easy".
- Deferred questions are recorded in `warning` callouts, and resolved ones are removed.
- `hugo --gc --minify` finishes with no errors and no warnings.
- The change is committed directly to `main` and pushed to `origin`.
