---
name: wiki-ingest
description: Compile source files from `raw/`, or a web page by URL, into wiki notes and archive them to `raw/processed/`. Use when the user says "ingest", "process raw/", "compile my notes", "import this file", "ingest this URL", or "clip this article", or drops a file into `raw/`. For a direct request with no file or URL, use wiki-create.
argument-hint: "[file|url]"
---

# Wiki Ingest

Compiles files in `raw/` into `wiki/concepts/`, as ordered steps under `AGENTS.md` §4.

## Steps

1. **Clock.** Read it once (`AGENTS.md`) and reuse it for every timestamp and the log entry.
2. **Scan.** Given a URL, fetch it into `raw/` first ([below](#ingesting-a-url)). Otherwise list
   `raw/`, excluding `raw/processed/` and `raw/assets/`; if it is empty, report that and stop.
3. **Read the source** in full before deciding anything (a long PDF in page ranges). A binary the
   notes will embed goes to `raw/assets/`; a binary that is itself the source is archived to
   `raw/processed/` like any other.
4. **Find the core.** One source becomes **one note** (`AGENTS.md` §4), however many concepts it
   holds. Its central subject sets the title, domain, and tags; list the key ideas, claims, and
   examples worth keeping.
5. **Search before writing.** Search `wiki/concepts/` by filename *and* by content (name, acronym,
   plurals, synonyms). Unless a page clearly covers the concept, also grep `wiki/INDEX.md` for those
   terms and read the likely domain group (`grep -n '^##'` gives its range), shortlisting from its
   summaries. Never read the whole index.

   | Result | Action |
   | --- | --- |
   | No page covers the source's subject | **Create** the note |
   | A page covers a concept the source builds on | **Link only**: the new note links to it; it may gain a link back (step 7) |
   | A page already covers the source's own subject, or overlap is ambiguous | Ask the user; never create a near-duplicate |

6. **Write.**
   - **Create:** one new file with `AGENTS.md` §3 frontmatter, named after the source per the
     `AGENTS.md` §2 table. Body: the H1; a summary paragraph (what the source argues or shows,
     linking its parent concept); `## Key Points`, the core content as bullets in your own words,
     one idea each, grouped under `###` headings when long; then Open Questions (if any), Related
     Concepts, and References. Other concepts the source introduces stay bullets here, linking any
     existing page; never create a separate note for them.
   - **Existing notes are read-only** (`AGENTS.md` §4). Never add the source's concepts to them,
     however relevant: many sources merged into one shared note break it. That knowledge lives in
     the new note, which links to the existing ones.
   - **Conflict:** never silently pick a winner. Record both positions with their sources, naming
     the existing page if it holds one, under the new note's `## Open Questions & Disagreements`,
     then tag it `needs-review`. A conflict raised only in your chat summary will be forgotten.
   - Tags and folder with [`tag-taxonomy`](../tag-taxonomy/SKILL.md) on the new note; body per
     [obsidian-syntax.md](../wiki-lint/references/obsidian-syntax.md).
7. **Link both ways.** Outbound links from the new note. It also gets a link back
   from at least one related existing note: one bullet under its `## Related Concepts` saying why
   the new note matters there (add the section if missing), and a bumped `updated`. This is the
   only change an existing note receives.
8. **Archive the source** to `raw/processed/` **only after** steps 6–7 succeed. If ingestion fails
   or is aborted, leave it in `raw/` so it is retried.
9. **Audit trail, last.** Put the archived path in the new note's `sources`, update
   `wiki/INDEX.md`, and write **one** `ingest` log entry with a `Source:` clause, per
   [`wiki-audit-trail`](../wiki-audit-trail/SKILL.md).
10. **Verify and report.** Run `AGENTS.md` §9 on every touched note (report semantic findings; don't
    fix them) and the obsidian-syntax.md Checks on every touched body. Summarize files ingested,
    notes created or updated, links added, and any conflicts or open questions.

## Ingesting a URL

1. **Already ingested?** `grep -rlF '<url>' raw/ wiki/concepts/` (a PDF can't be grepped, but the
   notes made from it list the URL in `sources`). On a hit, report it and stop, unless the user
   asks for a refresh.
2. **A paper or other PDF:** download the PDF itself to `raw/<snake_case_title>.pdf`; never clip it.
   Figures the notes discuss are rendered to `raw/assets/` (step 3).
3. **Any other page:** fetch it with your web tool, or ask the user to paste its text if you have
   none. Clip its readable text (headings, body, tables, code; no navigation, ads, or comments) to
   `raw/<snake_case_title>.md`, whose first line is `Source: <url> (fetched <clock reading>)`.
   Images are saved to `raw/assets/` only if the user asks.
4. Continue at step 3 with that file. In step 9, `sources` gets both the archived path and the
   quoted URL.

## Definition of Done

Every step above is complete and `AGENTS.md` §9 passes on every touched note, plus:

- [ ] Every source was read in full and compiled into exactly one note.
- [ ] `git diff` of each existing note shows only added `## Related Concepts` bullets and `updated`.
- [ ] Conflicts are recorded under `## Open Questions & Disagreements`, not only in chat.
- [ ] Every touched body passes the obsidian-syntax.md Checks.
