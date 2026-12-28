---
title: "How the vault actually runs"
type: reference
tags: [vault, engine, workflow, newsletter, research, automation]
created: 2026-08-26
updated: 2026-12-28
---

# How the vault actually runs

This is the sequence map: what happens when a newsletter gets made, what happens when a topic gets
researched, and which parts are automatic versus which parts are a person or a model deciding something.

Everything below was checked against the scripts and the timer list on 2026-12-28, and the file names are
given so any of it can be checked again.

## The thing to understand first

**The vault has almost no autonomous agents.** It has three things that are easy to confuse:

1. **Scripts.** Ordinary Python and shell that fetches, filters, ranks, renders and checks. Most of the
   engine is this, and most of it makes no model call at all.
2. **Narrow model calls inside those scripts**, listed further down. Each does one job: search for
   headlines, draft a synthesis, flag a suspect claim, judge a flagged claim, criticize a finished issue.
3. **The session.** A Claude Code conversation doing the editorial work between script runs, with
   subagents (separate model runs, each given one task) for writing, criticism and fact audits.

Nothing that runs on a timer here writes an article or publishes one. The operator chooses the stories
and says when an issue is done.

**Every claim carries a label.** FACT means it was checked against a primary source. Assessment is the
desk's own reasoning, Speculation is a guess, and Unverified is probably right but unread. Anything a
model produces starts as Assessment or Speculation.

## What runs on a timer

Three daily jobs feed the newsletter. All times are Japan time.

| When | What | Model call | Output |
|---|---|---|---|
| Daily 03:30 | `light_gather.py` | None | `00_inbox/light-scan.md` |
| Daily 07:30 | `awards_watch.py` | None | `10_staging/awards-log.tsv`, plus the few awards worth reading |
| Daily 13:00 | `newsletter_gather.sh` | Yes | `00_inbox/newsletter-candidates-<date>-gather.md` |

`light_gather.py` reads 15 RSS feeds, filters headlines on a keyword list, and flags anything whose
subject already appeared in a past issue. A test asserts that it never reaches a model.

`awards_watch.py` reads the Department of War's daily contract announcements and logs the ship-repair
ones. It passes one along only when it says something about capacity. Contracting itself is not a story.

`newsletter_gather.sh` works at headline level. It walks seven Navy news listings, reads the morning feed
scan, then searches a list of subject areas for 10 to 15 candidates. Dates come from the article page,
never from a search summary. It writes that one file and never commits or publishes. A day it misses is
listed in `00_inbox/gather-missing.md`.

Two more scripts have no timer on this machine and are run by hand: `nsi_watch.py` compares the NAVSEA
Standard Items (the Navy's standard ship-repair work requirements) with the last copy, and
`predictions_due.py` lists the newsletter's predictions that are ready to be graded.

## Loop one: making a newsletter issue

```
  [timer]    light_gather.py, awards_watch.py, newsletter_gather.sh
      |
      v
  [script]   selection_pool.py
               the week's candidates, plus those parked in the last 8 weeks
      |
      v
  [session]  selection loop: five agents argue over the pool
               every pick is checked against the released issues
               once a month, a thread pass looks for stories that span weeks
      |
      v
  [operator] picks the stories from a menu. Nothing is written before this.
      |
      v
  [script]   interrogate_story.py, once per story
               what would a reader ask, and what is still unknown?
      |
      v
  [session]  research each story from four sides:
               primary / official / precedent / counter-evidence
               an empty counter-evidence search is a weak search, NOT proof
      |
      v
  [session]  one writer and one blind critic per article
               -> 10_staging/newsletter-<week>/
      |
      v
  [script]   publish_newsletter.py    (checks the form, renders the PDF)
      |
      v
  [model]    critique_issue.py attacks the whole draft
  [session]  answers EVERY objection in writing: FIXED / DISPUTED / ACCEPTED
      |
      v
  [session]  fact audit, sentence by sentence, one auditor per article
               CONFIRMED / WRONG / OVERSTATED / UNSUPPORTED
      |
      v
  [operator] reads the PDF and says the issue is done
      |
      v
  [session]  move it to 20_curated/projects/waterfront-brief/
             and list it on the series index
      |
      v
  [script]   publish_garden.sh      (the gate, below)
```

The loop can run several times between the render and the operator's yes. Rendering makes no model call,
so an issue is rendered as often as it needs to be.

**A draft is not published work.** An issue stays in `10_staging/newsletter-<week>/` until the operator
says it is done. Moving it into `20_curated/` publishes it, because the garden sync ships everything there.
`release_gate.py` blocks a publish if an unlisted issue is sitting in curated.

**A released issue is frozen.** A correction goes through `corrections_log.py` and appears in three
places: a dated note in the issue, the corrections page, and a new PDF.

## Loop two: researching a brain topic

```
  [operator] gives a topic (typed here, or sent to the Signal group)
      |
      v
  [script]  expand.py "topic"
              |
              +- [model] write search queries              (label: search)
              +- [script] gather results, rank them
              +- [script] ingest.py each source            -> 10_staging/<topic>/sources/
              |             asks each site once, under its own name; a site that refuses
              |             automated readers is reported as OPEN IN CHROME, and bot
              |             checks are quarantined, not ingested
              +- [model] draft a labelled synthesis        (label: expand)
                          -> 10_staging/<topic>/synthesis.md
                             with a source ledger and open questions
      |
      v
  [session] read the sources, check the claims, rewrite honestly.
            Everything a model produced is Assessment or Speculation by default.
            FACT is only for what was verified against a primary source.
      |
      v
  [session] promote the keepers -> 20_curated/topics/<category>/<topic>/
      |
      v
  [script]  publish_garden.sh      (the gate, below)
      |
      v
  [session] reply with the garden link (over Signal, if that is where it came from)
```

For a single URL rather than a whole topic:
`ingest.py "<url>" --topic <t>`.

Government sources do not go on a wanted list, because law and filings are public and machine-readable.
`lib/routing.py` sends eCFR, SAM, congress.gov, govinfo, GAO and the Federal Register to real APIs. Two
hosts (`cbo.gov` and `commerce.gov`) refuse this network outright; the answer there is a different
publisher of the same record, and `BLOCKED_HOST_ALTERNATES` carries the known ones.

## Every model call in the scripts, and what it is for

| Where | Job |
|---|---|
| `newsletter_gather.sh` | Find the day's newsletter candidates |
| `lib/searcher.py` | Turn a topic into search queries and rank the results |
| `expand.py` | Draft the staged synthesis |
| `interrogate_story.py` | Ask what a picked story leaves unanswered |
| `ground_check.py`, finder | Read a note against its sources and flag suspect FACTs |
| `lib/jev_finder.py` | A second finder, from a different company's model |
| `ground_check.py`, arbiter | A stronger model re-reads each flagged claim and rules on it |
| `jev_judgments.py` | Two yes-or-no judgments that warn and never block |
| `critique_issue.py` | Attack a finished newsletter draft |
| `plain_check.py` | Warn where the language is not plain |

`newsletter_draft_daily.sh` can also draft with a model, but it is not on this machine's timer.

The two-stage grounding split is the design worth knowing: **the finders over-flag on purpose.** They are
quick, and what they flag is re-read by the arbiter before anything blocks a publish. So a finder flag is
not a verdict.

The check has a limit. It grades only the sentence that carries each FACT label. That is why every issue
also gets the sentence-by-sentence audit in loop one.

## The publish gate, in order

`publish_garden.sh` runs fifteen checks before anything ships. Any check not marked "warns only" stops the
publish when it fails.

1. Rebuild the source register.
2. Validate the frontmatter on every curated note.
3. Check that no alias collides with a page's own address.
4. Run the quick regression suite (`run_checks.py --quick`).
5. Freeze guard: no released issue was edited.
6. Grounding pass on changed newsletter files. `VAULT_GROUND_ALL=1` includes the rest of the garden. If
   the checker cannot run, the publish stops, so a broken check never looks like a clean one.
7. The two yes-or-no judgments (warns only).
8. Citations: every cited address exists, and no FACT rests on a page nobody fetched.
9. No unreleased issue is parked in curated.
10. Every released issue answered its critic, with no blank responses.
11. Selection ledger (warns only).
12. Print drift: no issue is newer than its PDF.
13. FACT-label lint (warns only).
14. Style lint (warns only).
15. Plain-language check (warns only).

Then it copies `20_curated/` into the garden, withholds any PDF whose issue is missing or held back,
drops the claim labels from the web copy of recent issues, and pushes.

**The script writes its own receipt.** Run with `--check-only`, it pushes nothing and records every gate
as ran ok, ran warn, FAIL or NOT RUN. This exists because an issue once went live after someone reported
that the gates had passed when only some of them had run. Now whoever pushes runs the full check on the exact
version being pushed.

## Seeing what a run used

Each metered run writes a manifest to `90_meta/runs/`, split by model and by the job that made the call.
`cost_report.py` reads the ledger and prints that split plus a **cache hit rate**, the share of input the
model had already read.

That rate is the alarm. If it falls toward zero, caching has broken and use climbs before anything else
looks wrong. Grounding a newsletter issue reads zero by design, because every article has its own sources
and there is nothing to reuse. Every run also has a hard ceiling checked before each call, so a loop
cannot run away.

## Where things live

| Path | What |
|---|---|
| `00_inbox/` | Fast capture and timer output, pre-staging |
| `10_staging/<topic>/` | Sources plus a synthesis. Unverified. Drafts live here |
| `20_curated/` | Promoted, trusted notes. **Everything here publishes to the garden** |
| `90_meta/` | Rules, run manifests, the defect ledger |
| `_scripts/` | The engine. Run Python with `_scripts/.venv/bin/python3` |
| `_library/research` | The defense vault, read-only, never a source for anything published here |

## See also

- [How The Waterfront Brief is made](projects/waterfront-brief/how-it-works): the editorial method:
  what it searches for, what it screens against, how a fact gets checked.
