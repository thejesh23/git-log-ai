# Apache DataFusion: your first Rust PR to a SQL query engine

> Published Nov 29, 2026 as [git log --ai #007](https://gitlogai.substack.com/p/apache-datafusion-your-first-rust). Numbers checked 2026-11-29 12:14 UTC; follow the live links for today's state.

**Today's repo: [apache/datafusion](https://github.com/apache/datafusion)**
9,691★ · picked for how many newcomers it merges · Rust · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Medium. A big Rust workspace, and you may wait for an issue.
- **Setup time:** an evening. The first `cargo build` of the whole workspace is slow.
- **Free beginner issues:** 6 of 22 ([live list](https://github.com/apache/datafusion/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 6 days (median over the last 30 days)
- **Paperwork:** No CLA check on PRs
- **AI-written code:** allowed with real human supervision; no autonomous agents ([policy](https://github.com/apache/datafusion/blob/main/docs/source/contributor-guide/ai-policy.md))

*Checked Nov 29, 12:14 UTC.*

## `git clone` · what it is

DataFusion is a query engine: give it SQL (or a DataFrame), and it plans,
optimises and runs the query over Parquet, CSV, JSON and other files, very
fast. It's not a database you install. It's the engine other projects build
databases and analytics tools on, and it's an Apache Software Foundation
project with many companies contributing.

For a newcomer it's a good place to learn how SQL actually runs: parsing,
logical plans, optimiser rules, physical execution. Each of those is its own
crate, so a fix to one function's error message doesn't require
understanding the rest.

## `tree` · where things live

- `datafusion/sqllogictest/test_files/`: SQL tests as plain `.slt` text files.
  Most bug fixes add a case here.
- `datafusion/functions/`: the built-in SQL functions. Common beginner territory.
- `datafusion/sql/`: turns SQL text into a logical plan, including error
  messages and "did you mean" hints.
- `datafusion/optimizer/`: the rules that rewrite plans.
- `datafusion/physical-plan/`: the operators that actually run queries.
- `docs/source/contributor-guide/`: the guide you should read first.

## `make` · build it and run the tests

From the [development environment guide](https://github.com/apache/datafusion/blob/main/docs/source/contributor-guide/development_environment.md).
You need Rust (installed with `rustup`) and `protoc` 3.15 or newer.

```bash
git clone https://github.com/<your-username>/datafusion.git
cd datafusion
git submodule update --init --recursive
cargo build
cargo test --profile=ci --test sqllogictests
```

The [testing guide](https://github.com/apache/datafusion/blob/main/docs/source/contributor-guide/testing.md)
recommends the `sqllogictests` suite as the fast way to check most SQL
behaviour, and testing one crate at a time, such as
`cargo test -p datafusion-optimizer`.

**Tried it:** a shallow clone took 4 seconds and 85 MB for 3,963 files, plus
3 submodules of test data. On a recent first-time PR the project's CI ran
42 checks.

## `git checkout -b first-pr` · how to get your first issue

DataFusion has an open-contribution rule: anyone can work on any issue, and
you claim one by commenting the single word `take` (and `untake` if you
stop). Read the comments first. If someone has an open PR for it, review
theirs instead of starting a duplicate.

The honest state today: of 22 open `good first issue` tickets, 16 are taken.
The 6 [free ones](https://github.com/apache/datafusion/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee)
are mostly older ones with long discussions. The newest,
[#27239](https://github.com/apache/datafusion/issues/27239), was split into
batches of test files that people have already claimed. So:

1. **Find your own bug in error messages and functions.** Run odd SQL
   through `datafusion-cli` and look for wrong answers or confusing errors.
   Today's example PR started exactly like that.
2. **Check the live list weekly**, and `take` an issue only if you'll start
   it this week.
3. **Review someone else's PR.** The guide says review time is the project's
   scarcest resource and asks newcomers to help with it.

## `git show` · a real first PR

[#27674](https://github.com/apache/datafusion/pull/27674) came from a
first-time contributor who noticed a problem with DataFusion's "Did you
mean ...?" hint for misspelled functions. It suggested a function for any
name, however far off (`zzzzzzzzzz()` became `list_zip`), and the suggestion
for the same typo could change from run to run. They filed
[#27673](https://github.com/apache/datafusion/issues/27673) and opened the
PR four minutes later: a distance cutoff and a fixed tie-break order in one
file, plus tests in Rust and in a `.slt` file. The first approval, calling it a
nice improvement to the error message, came within 14 hours; a second
reviewer approved two days later, and it merged in five days.

**What to copy:** a precise problem statement with real examples, and tests
in the `.slt` files reviewers read first.

## `git log --author` · will your PR get merged?

In the last 30 days DataFusion merged 71 PRs, 56 of them from 37 different
authors outside the committer list. The median time from opening to merge
was about 6 days (135 hours).

**Bottom line:** outside PRs are the norm here; a small, well-tested fix
gets merged in about a week.

Rules to know before you open a PR:

- **At most 3 open, non-draft PRs** for anyone without write access. Coding
  agents flooded the queue, so this limit is enforced.
- **CI needs a committer's click** on your first PR. Mention a committer if
  nothing runs.
- **AI tools are allowed, but you must supervise them.** The [AI policy](https://github.com/apache/datafusion/blob/main/docs/source/contributor-guide/ai-policy.md)
  rejects fully autonomous agents and unreviewed "AI dumps". You must
  understand the whole PR and call out anything you're unsure of.
- **Answer all feedback.** PRs left waiting on the author for more than a
  few days are moved back to draft.
- **Getting help:** the [communication page](https://github.com/apache/datafusion/blob/main/docs/source/contributor-guide/communication.md)
  lists the Discord and mailing lists.

## `git push` · who this repo is for

Pick DataFusion if you know some Rust and SQL, or want to understand how a
query engine works from the inside. You'll learn more per line here than in
most projects. Skip it if your laptop struggles with large Rust builds, or
if you want a labelled issue handed to you today.

- [ ] Build the workspace and run the `sqllogictests` suite once.
- [ ] Read one `.slt` file in `test_files/` and add a query of your own.
- [ ] Try ten unusual SQL queries in `datafusion-cli` and note anything odd.

## `git log --oneline` · also worth a look

- **[react/react-native](https://github.com/react/react-native)**: build
  mobile apps with React. 25 of 28 beginner issues free; median merge
  about a day.
- **[apache/wicket](https://github.com/apache/wicket)**: a component-based
  Java web framework. All 8 beginner issues free; 49 outside PRs merged in
  30 days.
- **[NixOS/nix](https://github.com/NixOS/nix)**: the Nix package manager, in
  C++. 26 of 28 beginner issues free; read its AI policy first.
- **[nginx/nginx](https://github.com/nginx/nginx)**: the web server, in C.
  2 of 12 beginner issues free; you must sign F5's CLA.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
