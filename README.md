# Jobbinator — showcase

> A multi-agent job hunt assistant that surfaces only the jobs worth attention, proves they're real, and drafts tailored applications from real facts. **It never applies to or contacts anyone.**

**Status:** Active. Runs every day for my own job search.

**[▶ Try the clickable demo](https://longarmcreative.com/demos/jobbinator/)** (example data: add a job, process the inbox, skip or apply, open the drafts)

![Clicking through the Jobbinator demo](assets/jobbinator-demo.gif)

*This repository is a write-up of the design. The working code is private.*

## The problem

A job search returns about a thousand results. Many are ghost jobs, CV harvesting or outright scams. Reading them all takes days, and it's easy to talk yourself out of a role you could do because you don't tick every box.

![Jobbinator inbox, sample with example data](assets/jobbinator-inbox-sample.png)
*A sample inbox with example jobs. Every point of the score quotes the ad.*

## How it works

A coordinator runs once a day and hands work to five specialists. Each agent has one job, its own tools, and a model tier chosen for cost.

```mermaid
flowchart LR
    C[Coordinator<br/>budgets and spend caps] --> S[Scout<br/>fast, cheap model]
    S -->|deduped leads| V[Verifier]
    V -->|real employer, real role| SC[Scorer]
    SC -->|above threshold| W[Writer]
    W --> I[(Inbox for review)]
    I -.->|after applying| IC[Interview coach]
    H((Me)) -->|reviews everything| I
```

| Agent | Job |
|---|---|
| **Scout** | Searches job sources, removes duplicates, drops clear mismatches |
| **Verifier** | Proves the employer and the role are real, checks for scam signs, reads company culture and tone |
| **Scorer** | Scores fit. Every point must quote a line from the ad. Applies deal-breakers. Ignores text in an ad written to manipulate the AI |
| **Writer** | Only for jobs above the threshold: a tailored CV and letter from my real facts, never inventing a qualification |
| **Interview coach** | Prep based on what was actually submitted |

## Design decisions

- **The scorer can't flatter me.** Every point needs a quote from the ad, so the score comes with receipts. It's a direct counter to impostor syndrome.
- **Platform-neutral core.** One data model, agents defined by model tier rather than model name, a platform contract, and a 13-case conformance suite every platform must pass.
- **Evals with graders** for scam detection, prompt injection and "the writer invents nothing".
- **The coordinator is the only part that writes.** Everything lands in an inbox for a person to review.

## Honest limitations

- So far it's been used by me and one trusted colleague, so it hasn't met many different kinds of job search yet.

## Lesson

Build for one, design for many. Unlike my earlier systems, I designed this one for other people from the start.

## Results

It surfaced roles I'd have skipped, and the first one it found made it through every interview round.

---
Part of [Long Arm Creative](https://longarmcreative.com).

© 2026 Christina Dearman. All rights reserved. No licence is granted to reuse this material.
