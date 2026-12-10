# stdlib: your first PR to JavaScript's numerical library

> Published Dec 10, 2026 as [git log --ai #020](https://gitlogai.substack.com/p/stdlib-your-first-pr-to-javascripts). Numbers checked 2026-12-10 11:53 UTC; follow the live links for today's state.

**Today's repo: [stdlib-js/stdlib](https://github.com/stdlib-js/stdlib)**
6,046★ · editor's pick · JavaScript · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Medium. Beginner issues are plentiful and reviews are fast, but setup takes an evening and the style bar is high.
- **Setup time:** 30 to 60 minutes. Node.js, GNU make and a C compiler; `make install` is most of it. A ready-made dev container skips the setup.
- **Free beginner issues:** 127 of 132 ([live list](https://github.com/stdlib-js/stdlib/issues?q=is%3Aissue+is%3Aopen+label%3A%22Good+First+Issue%22+no%3Aassignee))
- **Time to merge:** about a day for outside PRs (median over the last 30 days)
- **Paperwork:** a box in the PR template saying you've read the contributing guide, which includes the Developer's Certificate of Origin. No CLA.
- **AI-written code:** allowed, with disclosure. The PR template asks whether you used AI and how, and wants a short note such as "written primarily by Claude Code".

*Checked Dec 10, 11:53 UTC.*

## `git clone` · what it is

stdlib is a standard library for numerical computing in JavaScript: math
functions, statistics and probability distributions, linear algebra
(BLAS), multidimensional arrays (ndarrays), random number generators, and
plotting. Many functions also have a C version, used from Node.js as a
native add-on for speed.

It's one big monorepo of thousands of small packages, each with the same
layout: code, tests, benchmarks, examples and docs. It started in 2016 and
merged more than 500 PRs in the last 30 days.

## `tree` · where things live

- `lib/node_modules/@stdlib/`: every package, by area. For example
  `stats/base/dists/gamma/mean/` is the mean of a gamma distribution.
- Inside each package: `lib/` (JavaScript), `src/` and `include/` (C),
  `test/`, `benchmark/`, `examples/`, `docs/`, a `README.md`, and a
  `manifest.json` that lists what the C code depends on.
- `docs/contributing/`: the development guide, the package guide and a Git
  cheat sheet.
- `.devcontainer/`: a ready-to-use development container, also for
  GitHub Codespaces.

## `make` · build it and run the tests

From [CONTRIBUTING.md](https://github.com/stdlib-js/stdlib/blob/develop/CONTRIBUTING.md).
The main branch is called `develop`. The full history is large, so clone
with a limited depth:

```bash
git clone --depth=1 https://github.com/<your-username>/stdlib.git
cd stdlib
git remote add upstream https://github.com/stdlib-js/stdlib.git
make install
make init
git checkout -b first-pr
```

`make init` turns on Git hooks that lint each commit and run tests before
each push; the guide says skipping it is the most common mistake new
contributors make. For C changes, build one package's add-on with
`make install-node-addons NODE_ADDONS_PATTERN="stats/base/dists/gamma/mean"`.
Python, R and Julia are optional, for some tests and benchmarks.

**Tried it:** a shallow clone took 42 seconds and 1.3 GB for about 140,000
files, with no submodules. On a recent outside PR, CI ran 26 checks; the
slowest, the affected-package tests, took under 3 minutes.

## `git checkout -b first-pr` · how to get your first issue

There are three kinds of `Good First Issue`, and all are open to anyone:

1. **Tracking issues with many small parts.** For example,
   [#11743](https://github.com/stdlib-js/stdlib/issues/11743) asks to
   replace inline `0.0/0.0` NaN values in C files with stdlib's NaN
   constant. Each package is one small PR.
2. **Lint errors.** A bot opens issues such as
   [#17222](https://github.com/stdlib-js/stdlib/issues/17222) listing
   files that fail the linter.
3. **Broken links.** For example,
   [#17027](https://github.com/stdlib-js/stdlib/issues/17027) lists a
   dead link in the docs.

You can't claim issues here. A bot comment on each one explains why: say
how you plan to fix it if you like, but the first good PR wins.

## `git show` · a real first PR

[#17198](https://github.com/stdlib-js/stdlib/pull/17198) was its author's
first PR to stdlib. It took one part of tracking issue #11743: in
`stats/base/dists/gamma/mean`, the C code returned `0.0/0.0` for invalid
input. The fix returned `STDLIB_CONSTANT_FLOAT64_NAN` instead and added the
NaN package to `manifest.json`, 8 lines added and 3 removed across 2 files.
The description listed how it was checked: compiled with strict warnings,
a small C test of the edge cases, and the manifest parsed as JSON.

Two things went wrong, both easy to fix. A bot pointed out that the
description was missing the template's "Read, understood, and followed the
contributing guidelines" checkbox. Then the maintainer left two one-line
suggestions on include order and style, and the author accepted them. It
merged four days after it opened; the review itself took a few minutes.

**What to copy:** keep the PR template, including the checkboxes, and
match the code of a package that already made the same change.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 521 PRs. About 280 of them came from
50 outside contributors, with a median of about a day from opening to
merge. A quarter merged within 6 hours; a quarter took more than 3 days.
Two contributors wrote more than a third of the outside PRs, but 28 people
had just one or two merged. One maintainer merged nearly all of them.

Of the 661 PRs opened in the last 30 days, 422 have merged, 23 were closed,
and 216 are still open.

**Bottom line:** a small PR that follows the template and matches the
surrounding code is very likely to merge within days. PRs that ignore the
guidelines may be closed without review.

Rules to know before you open a PR:

- **Open it against `develop`,** from your own branch.
- **Fill in the whole PR template:** the issue it resolves, the package you
  copied from, the contributing-guide checkbox, and the AI questions.
- **Commit messages** use prefixes such as `fix:`, `docs:` and `refactor:`,
  usually with the package path, as in today's example.
- **Tests come with every bug fix and feature,** and lint must pass.
- **Getting help:** the project's Zulip chat.

## `git push` · who this repo is for

Pick stdlib if you know JavaScript or C and enjoy careful, consistent
work. Its packages all look alike, so once you've studied one, you can
contribute to hundreds. Skip it if you want a quick setup, or if style
reviews frustrate you.

- [ ] Run `make install` and `make init`, or open the dev container.
- [ ] Read one package end to end: `lib/`, `src/`, `test/` and `manifest.json`.
- [ ] Pick one part of a tracking issue and find a package that already did it.

## `git log --oneline` · also worth a look

- **[HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything)**: games
  for learning any topic, in JavaScript. No free beginner issues, but 11
  outside authors merged PRs last month; median merge about 7 hours.
- **[tiann/iDroid](https://github.com/tiann/iDroid)**: an app that runs
  iOS inside Android, in C++. No free beginner issues, but 8 outside
  authors merged PRs last month; median merge about 2 hours.
- **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)**:
  an inference engine that runs models across GPU, RAM and SSD, in Rust.
  No free beginner issues, but 8 outside authors merged PRs last month;
  median merge about 10 hours.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
