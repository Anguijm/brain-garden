---
type: project
title: "The YOLO research wiki"
status: curated
created: 2026-10-15
tags: [projects, yolo, ai-agents, loops, wiki, youtube]
---

<!-- Promoted 2026-10-15 after the operator's ruling of the same day ("Go host that wiki
     somewhere, make it a link to the brain"). The full record with the evidence is in
     10_staging/yolo-wiki/synthesis.md (private); this is the public pointer. -->

# The YOLO research wiki

> For most of 2026 an automated loop read YouTube channels about building with AI and turned
> each new video into a card. The loop is off. What is left to read is one page of lessons,
> "What the yolo experiments taught us", at https://anguijm.github.io/llm-wiki-hub/ and this
> is its door from the garden.

## What it is now

The wiki used to be a mirror of every card, with a page for each. On 2026-12-28 it was
replaced by a single page that says what the experiments taught: what worked, what was
tried and dropped, and what was never tested.

FACT: the card file in the YOLO repo, counted on 2026-12-28, holds 48 ideas carried through
to a verdict, 38 adopted and 10 discarded. Another 90 are marked adopted with no result
recorded, so read those as ideas and not as findings. The newest card was added on
2026-12-10.

Nothing feeds the page on a schedule. The YouTube scan has been off since 2026-10-17, and
the daily copy into the wiki went off on 2026-12-28.

## Where it lives

- The lessons page: https://anguijm.github.io/llm-wiki-hub/
- The old wiki pages, kept in the repo's history: https://github.com/Anguijm/llm-wiki-hub/tree/6bc1e90/wiki
- The experiments and the code: https://github.com/Anguijm/yolo-projects
- The page's source: https://github.com/Anguijm/llm-wiki-hub

## History: how the loop ran, as of October 2026

The YOLO projects repo began in 2026 as a set of autonomous overnight builds (single-file
web apps, games, tools) and grew a research loop: a GitHub Actions workflow that ran twice a
day, read the RSS feeds of 13 YouTube channels, fetched transcripts, and wrote a card for
each new video with the Anthropic model doing the reading. A second repo, the wiki hub,
mirrored those cards into a personal wiki in the style of Andrej Karpathy's "LLM wiki" idea.

FACT: by the 171 nightly run reports read on 2026-10-15, the loop had found 2,147 videos and
written 1,107 cards, 119 of them in October 2026 (the vault's record of 2026-10-15,
section 2). FACT: the wiki build that day rendered 1,138 pages (same record, section 3).

## History: the feed failures of August and October 2026

FACT: the nightly runs on GitHub's runners lost every feed on 2026-10-14 and 2026-10-15, lost
some on 2026-10-06, 10-12 and 10-13, and had two earlier blank nights on 2026-08-28 and
08-29. All 13 feed addresses answered normally from a home connection on 2026-10-15 (same
record, section 4). Assessment: the same addresses failed on the same night with a different
set of surviving channels each run, which reads as YouTube refusing requests from GitHub's
shared runner addresses, not as wrong channels.

The runs showed green through all of it, because the feed reader swallowed every error and no
step failed. That is the state failure chapter 23 calls lost: the loop kept going and nothing
noticed that its input was empty. It is the part of this history still worth reading.

As of the same date, three of the thirteen channels had never produced a card, and about half
of all cards came from one conference channel (same record, sections 4 and 6).

## See also

- **[Loops, graphs, and the state between them](topics/ai-engineering/23-loops-graphs-and-state)**: the chapter whose failure list this loop illustrated.
- **[AI engineering series](topics/ai-engineering/)**: the series this project sits beside.
