# pandas: how to land your first PR in Python's data library

> Published Nov 29, 2026 as [git log --ai #003](https://gitlogai.substack.com/p/pandas-how-to-land-your-first-pr). Numbers checked 2026-11-29 12:06 UTC; follow the live links for today's state.

**Today's repo: [pandas-dev/pandas](https://github.com/pandas-dev/pandas)**
50,661★ · picked for its clear claim process · Python, C and Cython · BSD-3-Clause

## `git status` · scorecard

- **Difficulty:** Medium. You build C extensions and pick your own issue.
- **Setup time:** about an hour. Creating the conda environment and compiling take the time.
- **Free beginner issues:** none labelled on purpose. 29 docs issues are open to claim ([live list](https://github.com/pandas-dev/pandas/issues?q=is%3Aissue+is%3Aopen+label%3ADocs+no%3Aassignee+-label%3A%22Needs+Triage%22+-label%3A%22Needs+Discussion%22+-label%3A%22Needs+Info%22+-label%3A%22Closing+Candidate%22))
- **Time to merge:** about 3 days (median over the last 30 days)
- **Paperwork:** No CLA
- **AI-written code:** allowed if you disclose the tool and model, and never let it write your comments ([policy](https://github.com/pandas-dev/pandas/blob/main/doc/source/development/contributing.rst))

*Checked Nov 29, 12:06 UTC.*

## `git clone` · what it is

pandas is the Python library most people reach for when they load a CSV,
clean a table, or group and summarise data. Its `DataFrame` is the
spreadsheet-like object at the heart of data science notebooks, and much of
the Python data world (scikit-learn, Seaborn, many company dashboards) sits on
top of it.

It's maintained by a mix of volunteers and paid maintainers, with new
releases every few months. Most of the code is Python, and the speed-critical
parts are written in Cython and C. A newcomer can do useful work without
touching the C parts.

## `tree` · where things live

- `pandas/tests/`: the test suite, laid out like the code. Every fix comes
  with a test here.
- `pandas/core/`: the Python code for `DataFrame`, `Series`, indexes, groupby,
  and reshaping. Most bug fixes land here.
- `doc/source/`: the documentation in reStructuredText, including the user
  guide and the API reference.
- `doc/source/whatsnew/`: one file per release. Bug fixes add a line here.
- `pandas/io/`: readers and writers for CSV, Excel, Parquet, SQL and more.
- `pandas/_libs/`: the Cython and C code. Leave this until later.

## `make` · build it and run the tests

From the [development environment guide](https://github.com/pandas-dev/pandas/blob/main/doc/source/development/contributing_environment.rst).
You need a C compiler first (on macOS, `xcode-select --install`). The
recommended path uses conda via Miniforge:

```bash
git clone https://github.com/<your-username>/pandas.git
cd pandas
conda env create --file environment.yml
conda activate pandas-dev
python -m pip install --verbose --editable . --no-build-isolation
```

Then run only the tests near your change, as the
[codebase guide](https://github.com/pandas-dev/pandas/blob/main/doc/source/development/contributing_codebase.rst)
shows:

```bash
pytest pandas/tests/indexes/categorical/test_category.py
```

The guide also has a pip-only path and a pixi path that copies the CI
environment. For a docs-only change you can skip compiling and edit the
`.rst` files directly.

**Tried it:** a shallow clone took 3 seconds and 82 MB for 2,701 files, with
no submodules. On a recent first-time docs PR the project's CI ran 7 checks;
the slowest, the Windows docs build, took 19 minutes. Code PRs run the full
test matrix, which takes longer.

## `git checkout -b first-pr` · how to get your first issue

pandas deliberately doesn't keep a `good first issue` list. Its
[contributing guide](https://github.com/pandas-dev/pandas/blob/main/doc/source/development/contributing.rst)
links a maintainer's essay arguing you should start with an issue you
actually care about. The rules are clear and enforced by a bot:

1. **Find an issue that's ready.** It must not carry `Needs Triage`, `Needs
   Discussion`, `Needs Info`, or `Closing Candidate`, and nobody may be
   assigned. The docs issues in the
   [live list](https://github.com/pandas-dev/pandas/issues?q=is%3Aissue+is%3Aopen+label%3ADocs+no%3Aassignee+-label%3A%22Needs+Triage%22+-label%3A%22Needs+Discussion%22+-label%3A%22Needs+Info%22+-label%3A%22Closing+Candidate%22)
   are the gentlest start.
2. **Comment `/take`** and the bot assigns it to you, only if you'll start
   it this week. You can hold at most two issues. If you don't open a PR or
   stay active for 7 days, it is released automatically.
3. **Link the PR to the issue** with `closes #1234`. A PR for an issue that
   isn't assigned to you gets a `Needs Issue Assignment` label and is unlikely
   to be reviewed.
4. **Hit a bug you can reproduce?** Adding a clear reproduction to a
   `Needs Triage` issue is useful work in itself, and it's how today's example
   PR started.

## `git show` · a real first PR

[#72262](https://github.com/pandas-dev/pandas/pull/72262) was a first-time
contributor's fix for a bug in `CategoricalIndex`: checking `x in index` gave
the wrong answer when the categories came from a `range`. They first tried
`/take` while the issue still needed triage; the bot declined, so they posted
a reproduction showing the bug was wider than reported. Once the issue was
confirmed, they took it and opened the PR the same day: 6 changed lines of
code, a 19-line test, and a whatsnew entry. The first review came within six
hours with one request, fix the pre-commit check, and it merged two days later.

**What to copy:** reproduce first, claim only when the issue is ready, and
send the fix, test, and whatsnew line together.

## `git log --author` · will your PR get merged?

In the last 30 days pandas merged 59 PRs. At least 7 came from 7 different
authors outside the core team; the rest are mostly maintainers. The median
time from opening to merge was about 3 days (62 hours).

**Bottom line:** a small, well-tested PR on an issue assigned to you gets
reviewed quickly here; what slows people down is skipping the `/take` step.

Rules to know before you open a PR:

- **No CLA.** Fill in the PR checklist: linked issue, tests, pre-commit, type
  hints, and a whatsnew entry for bug fixes.
- **AI tools are allowed, with conditions.** You must disclose which tool and
  model you used, review everything it produced, and run the project's
  [pandas-review](https://github.com/pandas-dev/pandas/blob/main/.agents/skills/pandas-review/SKILL.md)
  self-review skill until it reports "LGTM" or "NITS ONLY". Don't use AI to
  write your issue or review comments. Repeat offenders can be banned.
- **Stale PRs close.** After a maintainer asks for changes, you have 14 days
  to respond, then 7 more before the PR is closed and the issue freed.
- **Getting help:** pandas runs new-contributor meetings and a contributor
  Slack, listed on its [community page](https://pandas.pydata.org/docs/dev/development/community.html).

## `git push` · who this repo is for

Pick pandas if you use it at work or in class and have hit a bug or a
confusing doc page: that's exactly the kind of issue they want you to start
with. You need comfortable Python and the patience to set up a compiled
build once. Skip it if you want a list of ready-made tasks; you'll have to
read issues and choose.

- [ ] Build pandas in editable mode and run one test file.
- [ ] Read three open docs issues from the live list and pick one you understand.
- [ ] Comment `/take` on it only when you're ready to start this week.

## `git log --oneline` · also worth a look

- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)**: run large
  language models locally, in C/C++. 33 of its 35 beginner issues are
  unassigned; median merge about 22 hours. Read its AI policy first.
- **[OpenTTD/OpenTTD](https://github.com/OpenTTD/OpenTTD)**: the open source
  transport-tycoon game, in C++. 15 beginner issues free. It asks for no
  LLM-generated issues or PRs.
- **[wallabag/wallabag](https://github.com/wallabag/wallabag)**: a
  self-hosted read-it-later app, in PHP. All 5 beginner issues are free;
  median merge about 13 hours.
- **[apache/wicket](https://github.com/apache/wicket)**: a component-based
  Java web framework. 8 beginner issues free, 49 outside PRs merged in 30 days.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
