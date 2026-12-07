# Graphify: your first PR to the codebase knowledge graph

> Published Dec 7, 2026 as [git log --ai #019](https://gitlogai.substack.com/p/graphify-your-first-pr-to-the-codebase). Numbers checked 2026-12-07 15:51 UTC; follow the live links for today's state.

**Today's repo: [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)**
158,073★ · editor's pick · Python · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Medium. Reviews are fast, but the one beginner issue isn't a small task, so you find your own bug.
- **Setup time:** about 15 minutes. Python 3.11 or newer and `uv`; installing every optional grammar is most of it.
- **Free beginner issues:** 1 of 1, but it's a refactor across a module boundary, not a first task ([live list](https://github.com/Graphify-Labs/graphify/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to land:** about a day for outside PRs (median over the last 30 days)
- **Paperwork:** none. No CLA and no sign-off.
- **AI-written code:** welcome, with rules. Disclose real AI help in a `Co-Authored-By:` trailer, and write the PR description yourself ([CONTRIBUTING.md](https://github.com/Graphify-Labs/graphify/blob/v8/CONTRIBUTING.md#working-with-ai-coding-agents))

*Checked Dec 7, 15:51 UTC.*

## `git clone` · what it is

Graphify turns a codebase into a knowledge graph that a coding agent can query
instead of grepping. Type `/graphify .` in Claude Code, Cursor, Codex or one
of 20-odd other assistants, and it writes three files: an interactive
`graph.html`, a `GRAPH_REPORT.md` of the highlights, and a `graph.json` you
can query later.

Code is parsed locally with tree-sitter, with no LLM involved, and every edge
is tagged as either read straight from the source or inferred. Docs, PDFs and
images get a second pass from your assistant's model. The project started in
April 2026, passed 158,000 stars, and its company, Graphify Labs, is in Y
Combinator's Summer 2026 batch.

## `tree` · where things live

- `graphify/extractors/`: one file per language, dozens of them, from
  `sql.py` and `rust.py` to `cobol.py`. Most first PRs land here.
- `graphify/`: the pipeline itself: `detect`, `extract`, `build`,
  `cluster`, then reports and exports.
- `tools/skillgen/fragments/`: the source of the `/graphify` skill
  instructions. The skill files in `graphify/` are generated from these;
  never edit them by hand.
- `tests/`: about 700 test files, with sample code under
  `tests/fixtures/`.
- `ARCHITECTURE.md` and `CONTRIBUTING.md`: both worth reading first.

## `make` · build it and run the tests

From [CONTRIBUTING.md](https://github.com/Graphify-Labs/graphify/blob/v8/CONTRIBUTING.md).
Note that the main branch is called `v8`:

```bash
git clone https://github.com/<your-username>/graphify.git
cd graphify
git remote add upstream https://github.com/Graphify-Labs/graphify.git
git fetch upstream
git checkout -b first-pr upstream/v8
uv sync --all-extras
uv run pytest tests/ -q
uv run ruff check .
uv run pyright
```

Without `--all-extras`, tests that need the optional grammars are skipped.
To try your change for real, run Graphify on a small project of yours and
open the `graph.html` it writes.

**Tried it:** a shallow clone took 2 seconds and 49 MB for 1,413 files, with
no submodules. On a recent outside PR, CI ran the tests on Python 3.11 to
3.14 on Ubuntu; the slowest job took about 6.5 minutes.

## `git checkout -b first-pr` · how to get your first issue

The only `good first issue` is a three-month-old refactor. Almost 300 issues
were opened in the last 30 days, and most new ones get a PR within days. So
do what most first-timers here do:

1. **Run it on code in a language you know.** Then compare the graph with
   the code: a missing import, a table or class with an empty name, two
   nodes that should be one. Recent fixes covered SQL, C++, JavaScript
   `require()` and Python scopes.
2. **File the bug first.** Use the bug template: version, a tiny repro,
   expected and actual output. Today's example opened its PR 42 minutes
   after its own bug report.
3. **Search open PRs before you write code.** Some closed PRs here say
   "we went with" another PR for the same bug.

## `git show` · a real first PR

[#5256](https://github.com/Graphify-Labs/graphify/pull/5256) was the first
of its author's PRs to land here. They had found that a SQL table named in
Cyrillic, like `заказы_клиентов`, came out of the SQL extractor as a node
with an empty id, and every such statement pointed at that one bogus node.
The cause was in the grammar: tree-sitter-sql only reads ASCII names. They
reported it in [#5250](https://github.com/Graphify-Labs/graphify/issues/5250),
then sent a fix that adds 4 lines to `extractors/sql.py`: skip a node or edge
whose id is empty. A new 28-line test covers INSERT, DELETE, UPDATE and
SELECT. The description cited the rule it followed (fail closed rather than
guess), said what the fix doesn't do (recover the real name), and noted
that the tests only fail on a newer grammar than the one the lockfile pins.
It landed 26 hours after it opened.

**What to copy:** name the rule your fix follows, and say plainly what it
leaves unfixed.

## `git log --author` · will your PR get merged?

Here's the twist: the maintainer almost never presses Merge. They
cherry-pick each PR onto `v8` with your authorship kept, release it, and
close the PR with a comment such as "Landed in v0.9.127". So the PR shows
as closed, but the commit has your name on it.

Of the 523 PRs opened in the last 30 days, 311 landed this way, from 62
outside contributors, with a median of about 28 hours from opening to
landing. Another 8 merged normally, mostly README edits. 43 were closed
without landing, usually because another PR fixed the same bug, and 161 are
still open. One person, the founder, reviews and lands nearly all of it.

The backlog is big, though: about 830 PRs opened before November are still
open.

**Bottom line:** a small bug fix with a regression test is very likely to
land within a couple of days. Check that nobody else has already sent one.

Rules to know before you open a PR:

- **Prove the old failure.** A bug fix needs a test that fails without your
  change, not one that only passes with it.
- **One concern per PR,** branched from `upstream/v8`.
- **Follow the PR template.** It asks what you tested, as the commands you
  actually ran, and which rule your change protects.
- **Commit messages** use prefixes such as `fix(sql):` and `docs:`.
- **Getting help:** the project's Discord or GitHub Discussions.

*Disclosure: I've had 3 PRs land here, in July; none is in the numbers above
or used as an example.*

## `git push` · who this repo is for

Pick Graphify if you know Python and at least one other language well
enough to spot when a code graph gets it wrong. It's a good place to learn
tree-sitter, and the contributing guide teaches careful habits. Skip it if
you want a labelled issue to yourself.

- [ ] Run `uv sync --all-extras` and the full test suite.
- [ ] Read the extractor for a language you know, and its tests.
- [ ] Run Graphify on a small project of yours and look for one wrong edge.

## `git log --oneline` · also worth a look

- **[mxsm/rocketmq-rust](https://github.com/mxsm/rocketmq-rust)**: Apache
  RocketMQ messaging rebuilt in Rust. 12 of 13 beginner issues free; median
  merge about 4 hours.
- **[wordpress-mobile/WordPress-Android](https://github.com/wordpress-mobile/WordPress-Android)**:
  the WordPress app for Android, in Kotlin. 20 of 22 beginner issues free;
  median merge about a day.
- **[ankitects/anki](https://github.com/ankitects/anki)**: the
  spaced-repetition flashcard app, in Rust. 7 of 8 beginner issues free;
  median merge about 3 days.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
