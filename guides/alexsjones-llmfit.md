# llmfit: your first PR to the AI model fit checker

> Published Dec 13, 2026 as [git log --ai #022](https://gitlogai.substack.com/p/llmfit-your-first-pr-to-the-ai-model). Numbers checked 2026-12-13 17:33 UTC; follow the live links for today's state.

**Today's repo: [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)**
40,085★ · editor's pick · Rust · MIT

## `git status` · scorecard

- **Difficulty:** Medium. The build is quick and reviews are fast, but there's no labelled beginner issue right now.
- **Setup time:** about 15 minutes. Rust stable (1.85 or newer) and Python 3; the first `make build` is most of it.
- **Free beginner issues:** 0 of 0 ([live list](https://github.com/AlexsJones/llmfit/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about a day for outside PRs (median over the last 30 days)
- **Paperwork:** none. No CLA and no sign-off.
- **AI-written code:** no stated policy, but the repo has an `AGENTS.md` written for AI coding agents, and an AI bot reviews every PR ([AGENTS.md](https://github.com/AlexsJones/llmfit/blob/main/AGENTS.md))

*Checked Dec 13, 17:33 UTC.*

## `git clone` · what it is

llmfit answers a simple question: which open AI models will actually run
on this computer, and how fast? It detects your CPU, RAM and GPU (NVIDIA,
AMD, Intel or Apple Silicon), then scores hundreds of models for fit,
speed and quality, in a terminal app, a classic table or a web dashboard.

It can also download a model, serve it with a local runtime such as
Ollama or llama.cpp, and measure the real speed. Since February 2026 it
has passed 40,000 stars.

## `tree` · where things live

- `llmfit-core/`: the library. Hardware detection, the model database,
  fit scoring and benchmarks live here.
- `llmfit-tui/`: the `llmfit` program itself: the command line and the
  terminal app.
- `llmfit-core/data/community/`: shared benchmark results, one JSON file
  per run, grouped by GPU.
- `scripts/`: Python scripts that build the model database from Hugging
  Face. They use only the standard library.
- `data/`: generated model databases. Don't edit them by hand.
- `AGENTS.md`: the architecture in one page, written for AI agents but
  useful to anyone.

## `make` · build it and run the tests

From [CONTRIBUTING.md](https://github.com/AlexsJones/llmfit/blob/main/CONTRIBUTING.md):

```bash
git clone https://github.com/<your-username>/llmfit.git
cd llmfit
git checkout -b first-pr
make build
make test
make fmt
make clippy
cargo run -- system
```

The guide says most CI failures are unformatted code, so run `make fmt`
before every push. `cargo run -- system` shows the hardware llmfit
detects; `make run` opens the terminal app.

**Tried it:** a shallow clone took 3 seconds and 51 MB for 839 files, with
no submodules. On a recent run, CI ran the tests on Linux, macOS and
Windows; the slowest, Windows, took about 17 minutes. It doesn't run the
Python script tests on PRs, so run those yourself if you touch
`scripts/`.

## `git checkout -b first-pr` · how to get your first issue

There's no `good first issue` open, and one `help wanted` issue. But
llmfit has an unusual first contribution built in:

1. **Share a benchmark from your machine.** In the terminal app, pick a
   model, download and serve it, and run a benchmark with sharing turned
   on. llmfit forks the repo and opens the pull request for you; the
   [benchmarking guide](https://github.com/AlexsJones/llmfit/blob/main/docs/benchmarking.md)
   walks through it. Merged results become the measured numbers for
   everyone with the same hardware. They can wait a while for review.
2. **Fix an estimate you know is wrong.** If llmfit misjudges a model you
   run, or a model's size in its database, check the open issues and fix
   it with a test. Today's example is one of these.
3. **Add a model.** CONTRIBUTING.md has a seven-step recipe: add its
   Hugging Face ID to the scraper, regenerate, and open a PR.

## `git show` · a real first PR

[#1341](https://github.com/AlexsJones/llmfit/pull/1341) was its author's
first merged PR here. Someone had reported in
[#1338](https://github.com/AlexsJones/llmfit/issues/1338) that a
re-upload of one large model on Hugging Face made llmfit list it at 1,663
billion parameters instead of 1,105 billion. The fix capped the scraper's
estimate at the parameter count of the base model the re-upload declares,
in `scripts/scrape_hf_models.py`, with a regression test that failed
before the fix. The description gave the root cause, the fix and the test
results in short sections.

The AI review bot found a real hole: a base model that was itself packed
would cancel the cap. The author fixed it with another test. A second
contributor, who had planned to send the same fix, ran the script tests
locally instead, since CI skips them. The maintainer approved it, and it
merged 33 hours after it opened.

**What to copy:** explain the root cause before the fix, and treat the AI
reviewer's comments like any reviewer's.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 71 PRs, all merged by the
maintainer. 44 came from 25 outside contributors, with a median of about a
day from opening to merge. A quarter merged within 13 hours; a quarter
took more than six days. 22 of those contributors had just one or two PRs
merged.

Of the 91 PRs opened in the last 30 days, 60 have merged, 5 were closed,
and 26 are still open. The pace has been steady: between 39 and 112 merges
in every month since August.

**Bottom line:** a focused fix with a test, formatted and lint-clean, is
very likely to merge within a few days.

Rules to know before you open a PR:

- **One fix or feature per PR,** against `main`.
- **Run `make fmt`, `make clippy` and `make test`** before you push.
- **No `unsafe` code, and no `.unwrap()` on paths users hit.**
- **Don't edit the generated model databases.** Change the scraper and
  regenerate.
- **Getting help:** GitHub Discussions, which the guide suggests for ideas
  before you write code.

*Disclosure: I've had 2 PRs merged here this month; neither is in the
numbers above or used as an example.*

## `git push` · who this repo is for

Pick llmfit if you know Rust, or want a friendly place to learn it, and
care about running AI models locally. Skip it if you want a labelled issue
to yourself.

- [ ] Run `make build` and `make test`.
- [ ] Run `cargo run -- system` and check it detects your hardware right.
- [ ] Read `AGENTS.md` and the benchmarking guide.

## `git log --oneline` · also worth a look

- **[MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI)**:
  a Python framework for AI agents that can run fully offline. No free
  beginner issues, but 44 outside authors merged PRs last month; median
  merge about 9 hours.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
