---
tags: [project, open-source, evals]
status: public
repo: https://github.com/iamwaleediqbal/clickmail
live: https://clickmail-sigma.vercel.app/gym
stack: [Next.js, TypeScript, Tailwind, shadcn/ui]
updated: 2026-12-17
---

# clickmail

A mail client that exists to be operated by something that is not a person. 52 messages across 7 folders, with search, labels, spam and a composer. It is a public web page, so anyone can open it and use it.

It contains no grader, no tasks, no runs, no models and no keys. Those belong to [[agentscore]], which drives it from outside with a real browser. Back to [[Home]].

## The contract

Published on `window.clickmail`:

* `reset()`: discard everything and report the starting world
* `state()`: report the world as it stands
* `controls()`: report every control currently rendered

## Architecture

```mermaid
flowchart LR
  harness["agentscore<br/>Playwright"] -->|clicks, typing| page["clickmail page<br/>app/gym"]
  harness -->|reset, state, controls| contract["window.clickmail"]
  contract --> store["lib/mail<br/>state in localStorage"]
  page --> store
```

## State of the repo

* 11 commits. Latest (Aug 27, 2026): share card.
* Aug 26, 2026: validate what comes back out of storage, fix Compose clobbering a draft.
