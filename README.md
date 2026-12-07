# Knowledge Base

A personal, agent-maintained wiki of **compiled** knowledge — plain markdown, no database, no build step, no plugins.

Raw material (articles, papers, notes, transcripts, web pages) goes in. An AI agent reads it, compiles each source into one summary note of its core points, links it to what the vault already knows, and updates the index and activity log. What comes out is a wiki you can read start to finish, not a pile of clippings you have to re-read.

Inspired by [Andrej Karpathy's `llm-wiki` concept](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) and the "AI second brain" pattern.

---

## The core idea: compile, don't retrieve

Most note systems *accumulate*. You save an article, tag it, and hope to find it again. The knowledge stays scattered across the sources it arrived in.

This vault *compiles*. There is exactly one page per concept: the agent searches before it writes, and asks you rather than create a near-duplicate. A source is rewritten into one new summary note that links to the pages it builds on, so many sources never erode one shared note. Direct requests and answered questions merge into the existing page, which is rewritten as understanding deepens.

| | Typical note vault | This vault |
| --- | --- | --- |
| New source | Saved as one note shaped like the source | Rewritten as one summary note of its core points, linked to what the vault already holds |
| Same topic twice | Two notes, slowly diverging | Searched first; overlap becomes a question, never a duplicate |
| Organization | Folders + tags + search | Wikilinks + a curated index |
| Raw text | Kept verbatim beside the notes | Rewritten into notes; the original archived in `raw/processed/` |
| Maintainer | You, manually | An AI agent, by procedure |

---

## How it works

```mermaid
flowchart LR
    A["raw/ or a URL<br/>intake"] --> B{"AI agent<br/>AGENTS.md + skill"}
    B -->|"search first"| C["wiki/concepts/<br/>atomic notes"]
    B -->|"create and link"| C
    C --> D["wiki/INDEX.md<br/>wiki/log.md"]
    A -.->|"after success"| E["raw/processed/<br/>archive"]
    F["your question"] --> H["wiki/hot.md<br/>past routes"]
    H --> B
    B -->|"answer + file the insight"| C
```

**[`AGENTS.md`](AGENTS.md) and the skills in [`.skill/`](.skill/) are the entire runtime.** There is no code in this repository apart from the one-time setup script in [`script/`](script/) — no CI, no indexer. The agent reads `AGENTS.md`, opens the skill for the task at hand, and the file system is the only state. To change how the vault behaves, you edit a rule, not a program.

### Workflows

| Workflow | Skill | What happens |
| --- | --- | --- |
| **Ingest** | `wiki-ingest` | A file in `raw/` or a URL (a paper is downloaded as its PDF) → read it in full → find its core points → **search the vault first** → create one summary note and link it both ways → archive the source → update index and log |
| **Create** | `wiki-create` | A note you ask for directly with no source file: search, then create or expand the existing page |
| **Answer** | `wiki-query` | Check `hot.md` for a route from a past question, else read `INDEX.md` → read only the sections needed → answer **with citations** → file anything new back |
| **Maintain** | `wiki-maintain` | Rename, move, merge, split, or delete — every inbound link repointed, index and log kept in sync |
| **Lint** | `wiki-lint` | Structural and semantic audit of the whole vault, reported before anything is fixed |
| **Resolve** | `wiki-resolve` | Close open questions, fact-check stale claims, and expand stubs from cited sources |

Three more skills support these: `tag-taxonomy` (the controlled tag vocabulary that also decides a note's folder), `wiki-audit-trail` (the exact formats of `log.md` and `INDEX.md`, read by the other skills rather than invoked), and `git-commit-helper` (commit messages derived from the diff).

The answer workflow is the one most systems skip. Here, answering is a *write* operation: if the answer synthesized two pages into something neither contained, that synthesis becomes a page. An insight left in chat history is an insight lost.

---

## Repository structure

```text
.
├── AGENTS.md          # The rules: structure, note format, skill routing
├── README.md          # This file
├── script/setup.sh    # Links .skill/ into one agent's skills folder (see Setup)
├── .skill/            # The procedures, one folder per skill
├── raw/               # Intake queue: drop sources here
│   ├── assets/        # Images and PDFs embedded in notes
│   └── processed/     # Archive of what has been compiled
└── wiki/
    ├── INDEX.md       # Every page, grouped by folder, with one-line summaries
    ├── hot.md         # Routes from answered questions to the sections that answered them
    ├── log.md         # Append-only activity log
    └── concepts/      # One folder per domain tag — see wiki/INDEX.md
```

The folder rules and the note format are defined once, in [`AGENTS.md`](AGENTS.md) §2 and §3. Three details of the note format carry most of the weight:

- **`sources`** lists the archived files (and the URLs they were fetched from) a note was ingested from, and entries are never removed. Anything else a note relies on is cited under `## References`.
- **`## Open Questions & Disagreements`** is where conflicts go. When two sources disagree, the agent never silently picks a winner; both positions are recorded and the note is tagged `needs-review`.
- **`## Related Concepts`** explains *why* each link matters. A page with no links is treated as a defect.

---

## The audit trail

**[`wiki/INDEX.md`](wiki/INDEX.md)** — every page, grouped exactly as the folders are, with a short summary written so the agent can shortlist candidates without opening files. It is checked against the directory listing after every write.

**[`wiki/log.md`](wiki/log.md)** — one append-only line per request, newest first, tagged with its operation so it stays greppable:

```text
- **2026-10-22 13:14:46** · maintain · Created `[[concepts/data_governance/data_sanity_check]]` — cheap
  assertions that prove data is not obviously broken. Two open questions recorded; tagged `needs-review`.
```

`grep ' · query · ' wiki/log.md` shows every question asked of the vault, and what each one filed back.

**[`wiki/hot.md`](wiki/hot.md)** — the vault's memory of answered questions: each line routes a question to the note sections that answered it, so asking again skips reading index groups and the unread parts of long notes. It is a router, never a source; answers still read and cite the notes.

---

## Using it

### Setup

Claude Code, Gemini CLI, and GitHub Copilot each look for skills in their own folder: `.claude/skills/`, `.gemini/skills/`, and `.github/skills/`. These folders are per-user and git-ignored, so after cloning, run the setup script with the agent you use to link `.skill/` there and get the skills as slash commands (`/wiki-create`, `/wiki-query`, …; all but `wiki-audit-trail`). Pass `CLAUDE`, `GEMINI`, or `COPILOT`; run it again for each extra agent.

```bash
# macOS / Linux / WSL
./script/setup.sh CLAUDE
```

The script only creates the link. It skips an agent that is already linked and never overwrites an existing `skills` folder.

Every agent also reads `AGENTS.md` directly, so the links are a convenience, not a requirement.

### Day to day

**As a reader.** Open [`wiki/INDEX.md`](wiki/INDEX.md) and start from a summary that interests you. The vault is an [Obsidian](https://obsidian.md) vault — open the repository folder directly for graph view and working wikilinks — but every file is plain markdown and reads fine on GitHub or in any editor.

**To add knowledge.** Drop a file into `raw/`, or give the agent a URL, and ask it to ingest. Or just ask for a note on a topic directly — no source required.

**To ask a question.** Ask it. The agent cites the pages it used, tells you explicitly when the vault does not cover something, and files any new synthesis back.

**To keep it healthy.** Ask for a lint pass: the agent runs the structural and semantic checks in `AGENTS.md` §9 and reports before touching anything. Then ask it to resolve the open questions and stubs the pass surfaced.

Any agent that reads `AGENTS.md` can operate the vault: Claude, GitHub Copilot, Gemini, and anything else that honours an instructions file.

---

## Design rules worth knowing

A handful of constraints in `AGENTS.md` do the real work:

- **Markdown native.** No build scripts, no database, no plugin dependencies.
- **Single source of truth.** One page per concept. Duplicates get merged, not tolerated.
- **Never fabricate.** Only what the source or the user states, or well-established general knowledge. Inference is labelled as inference; ambiguity gets a question, not a guess.
- **Idempotent ingestion.** Processing the same source twice must not change the vault the second time.
- **Atomic transactions.** A task is done when the note, its wikilinks, the index, *and* the log are all consistent.
- **Guardrails.** Deleting notes or archived sources, wholesale overwrites, bulk edits across more than ~10 notes, rewriting log history, structural changes such as a new domain folder, and `git push` all require explicit approval.

---

## License

Personal knowledge base. Notes synthesize publicly available material; sources are credited in each page's `sources` frontmatter and `## References` section.
