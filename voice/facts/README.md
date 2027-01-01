# dataGriff facts — per topic

This directory is the source of truth for first-person claims dataGriff makes in hungovercoders content. **One file per topic**, so content-generating skills load only the facts relevant to what they're writing — not every fact ever captured.

## Convention

- One markdown file per topic at `voice/facts/<slug>.md`
- Slug is the topic name, lowercase, hyphenated. The `learn.` prefix is dropped.
  - `learn.claude-code` → `voice/facts/claude-code.md`
  - `learn.bento` → `voice/facts/bento.md`
  - `learn.aws-fundamentals` → `voice/facts/aws-fundamentals.md`
  - The hungovercoders brand journey → `voice/facts/brand-journey.md`
- Content-generating skills (hc-write-lessons, hc-launch, hc-review-blog, hc-review-series) load *only* the file matching the current series/post topic.
- `/hc-datagriff-interview` writes to the file matching the topic it was invoked with. If the file doesn't exist yet, it creates one.

## File format

Each topic file:

```markdown
# dataGriff facts — <Topic>

> Reminder: these facts are the source of truth for first-person claims about <Topic> in any hungovercoders content. Never invent specifics not listed here.

## <short title for this fact, kebab-case>
- **Date / period:** <when this happened, if relevant>
- **Fact (want):** <what dataGriff actually wanted when reaching for this>
- **Fact (first use):** <a specific real moment>
- **Fact (honest moment):** <a real failure or surprise>
- **Fact (verdict):** <today's view>
- **Fact (would do differently):** <retrospective>
- **Never claim:** <bullet list of forbidden framings>
- **Allowed framings:** <verbatim phrases the user actually said, so prose can quote or paraphrase recognisably>
- **Permissions:** <"use anywhere within <Topic> content" | "use with softening qualifier" | other>
- **Source:** <interview date, or other source>
```

## Facts from a build session

An interview is not the only source. What he types while the work is being done is his word too: what he wanted, the question he asked, the thing that stopped him, the verdict he gave. When a post comes out of a build session, harvest those messages into the topic file before drafting, quoted verbatim and dated, with the source recorded as the session. Mark what he did himself and what the agent did in its own sandbox, and put the second under **Never claim**. Leave verdict, would-do-differently and day-context as "not given" until he gives them.

When citing a fact, prose review skills use: *"per voice/facts/`<slug>`.md → `<fact short title>`"*.

## What's in here

`claude-code.md` — facts from the 2026-06-06 interview about Claude Code.

`slopstopper.md` — facts derived from the 2026-06-21 slopstopper install blog post (author's own prose).

`software-factory-unit.md` — facts from the 2026-11-14 interview about the BDD and contract driven Lambda template and the "repeatable unit of a software factory" idea. Also holds his own words from the 2026-11-15 session that added the queue, events and data contract. And from the 2026-11-21 to 22 session behind the testing trophy post.

`harlequin.md` — facts for part three of the DuckDB series (`learn.harlequin`), from his own messages and screenshots in the 2026-11-20 to 21 build session.

`streamview.md` — facts for the streamview and EventBridge tutorial (`learn.streamview`), from his message in the 2026-12-05 build session. Verdict and honest moment are still to be given.

`apic.md` — facts from the 2026-12-21 interview for the apic launch post: Harlequin as the inspiration, CLI and agent first, and the cold on the day he wrote it.

`full-stack.md` — facts from his own messages of 2027-01-01 for the post arguing that full stack should mean the API, event and data contracts.

(Other topic files will arrive as `/hc-datagriff-interview` is run for them.)
