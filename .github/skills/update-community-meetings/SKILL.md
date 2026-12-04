---
name: update-community-meetings
description: Polish Chinese AReaL community meeting minutes, translate them into an English README, and update meeting resource links, tables, and the next biweekly meeting date. Use when publishing bilingual meeting notes, repairing meeting tables, or maintaining the community meeting schedule.
---

# Update Community Meetings

Publish bilingual meeting materials with the smallest necessary changes. Run only the
stages requested: an index-only update must not rewrite existing meeting notes.

## Repository Layout

- `meeting/YYYYMMDD/README_CN.md`: Chinese meeting notes.
- `meeting/YYYYMMDD/README.md`: English notes and the meeting directory's landing page.
- [Meeting index](../../../meeting/README.md): upcoming and past meeting tables.
- [Existing bilingual notes](../../../meeting/20261031/): a structural example, not a
  source of current dates, action items, or project status.

Do not replace the repository's root README when publishing a meeting's main README. Use
repository-relative paths in commands and document-relative paths in links.

## 1. Confirm Inputs and Preserve the Baseline

1. Identify the meeting date, source notes, requested stages, and available agenda,
   slides, recording, or transcript links from the request and repository.
1. Resolve ambiguous dates or translation direction before editing. The standard
   bilingual workflow keeps Chinese notes and produces an English main README.
1. Check the working tree and read the affected files, nearby table rows, and applicable
   repository instructions. Capture the relevant pre-edit content for preservation
   checks; a dirty worktree may differ from `HEAD`.
1. Preserve existing user changes, concurrent file moves, and unrelated content. If
   edits conflict, ask before overwriting. Do not commit unless requested.

Use only supplied or verified source material. Do not invent missing links, meeting
records, owners, deadlines, technical identifiers, or project status.

## 2. Polish the Chinese Notes

1. Improve wording, punctuation, terminology, and heading hierarchy without changing the
   meaning. Correct terminology only when supported by the supplied material or reliable
   repository references; flag unresolved ambiguities instead of guessing.
1. Organize the existing content into a dated title, key decisions and updates, action
   items, and open questions. Keep every substantive decision and action item.
1. Preserve names, environment variables, model names, numerical results, and
   constraints. Distinguish submitted from merged PRs, experiments from validated
   support, and simulations from measurements on real workloads.
1. Keep action items in a three-column table: owner, action, and timeline/status.
   Preserve row count and ownership unless the source explicitly changes them.
1. State that status and relative timelines are as of the meeting date. Do not
   reinterpret a historical "next week" relative to today's date.

## 3. Produce the English Main README

1. Translate the polished Chinese notes completely into the meeting directory's
   `README.md`. Match the Chinese sections, action items, caveats, and figures.
1. Use natural technical English without strengthening claims or expanding uncertain
   acronyms. Reuse confirmed English spellings of names; otherwise retain the supplied
   names rather than inventing identities.
1. Add reciprocal relative language links between `README.md` and `README_CN.md`.
1. Retain existing useful material when updating a nonempty README rather than replacing
   it wholesale.

## 4. Update Meeting Tables and the Next Date

1. In the meeting index, update or add exactly one past-meeting row for the confirmed
   date. Reuse an existing row instead of creating a duplicate.
1. Preserve the existing headings, chronological order, four-column structure, date
   style, historical cell contents, and table formatting:
   - Upcoming: Date, Agenda, Slides, Recording.
   - Past: Date, Agenda, Slides, Recording / Transcript.
1. Put each resource in its matching column. Add a notes-directory link after any slide
   links in the Slides cell so readers reach the English README and its Chinese
   counterpart. Add direct language links if requested; do not add a new column.
1. Keep unknown resources blank or `TBD`, following nearby rows. Preserve all supplied
   URL parameters and fragments. Do not fabricate a slide deck or meeting recording.
1. Repair malformed rows locally: each header, delimiter, and data row must occupy one
   physical line, with the correct number of cells and no embedded blank lines.
1. Preserve existing column widths where possible. For long URLs, reuse the index's
   reference-link style and add unique definitions rather than reflowing the table.
   Adjust padding only on affected rows.
1. Calculate the next meeting as the latest confirmed meeting date plus **14 calendar
   days**, using date arithmetic across month and year boundaries. Keep the existing
   display format, currently `YYYY/MM/DD`.
1. Honor an explicitly supplied schedule change. If the calculated date is already past
   or conflicts with an existing confirmed upcoming date, ask which occurrence to
   schedule; do not silently invent skipped meetings.

Do not reformat the entire index or repair unrelated prose and links. A resource move
already made by the user should be preserved, with only its affected link or padding
adjusted when necessary.

## 5. Validate the Actual Output

Use [Markdown lint rules](../../../.markdownlint.yml) and the
[pre-commit configuration](../../../.pre-commit-config.yaml). Replace `YYYYMMDD` below
with the confirmed date, and include only the files changed by the requested stages:

```bash
markdownlint --config .markdownlint.yml \
  meeting/README.md meeting/YYYYMMDD/README.md meeting/YYYYMMDD/README_CN.md
git --no-pager diff --check -- \
  meeting/README.md meeting/YYYYMMDD/README.md meeting/YYYYMMDD/README_CN.md
```

- Verify tables with a GitHub Flavored Markdown parser or rendered preview, not just
  lint success. The index must still render as two four-column tables. Each bilingual
  action-item table must render with three columns and the source's action-item count.
- Confirm that the target date appears once in the past table, that no historical rows
  or cells disappeared, and that the next date is exactly 14 days after the confirmed
  anchor unless an explicit schedule override applies.
- Check new or updated relative links and reference definitions. A notes-directory link
  must resolve to an existing English README with a working Chinese link. Compare
  external URLs with their sources; do not claim live availability unless it was
  actually checked.
- Verify Chinese/English parity for names, dates, metrics, decisions, limitations,
  owners, and action statuses. A syntactically valid translation can still omit facts.
- Compare preservation against the pre-edit baseline, accounting for concurrent user
  edits rather than treating every difference from `HEAD` as your own change.
- Report missing validation tools or inaccessible sources explicitly. Prefer existing
  project tooling; do not change shared/global tool installations for this workflow.

**Formatter pitfall:** A bare `mdformat` installation without GFM/table support can
flatten pipe tables into paragraphs while subsequent format and lint checks pass. Avoid
whole-file formatting of existing tables. If formatting is necessary, use the
repository-configured environment with `mdformat-gfm`, `mdformat-tables`, and
`mdformat-frontmatter`, then verify the rendered table structure again.

## Completion

Report the changed files, the next meeting date when updated, checks performed, and any
unresolved source or validation limitations. Leave unrelated files untouched.

Example invocation (replace the date placeholder):

```text
/update-community-meetings Polish meeting/YYYYMMDD/README_CN.md, translate it into
the English main README, add the available links to the index, and schedule the
next biweekly meeting. Preserve existing table content and formatting.
```
