# Reverse API Engineer: first PRs here merge in hours

> Published Dec 29, 2026 as [git log --ai #029](https://gitlogai.substack.com/p/reverse-api-engineer-first-prs-here). Numbers checked 2026-12-30 04:24 UTC; follow the live links for today's state.

**Today's repo: [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)**
15,508★ · editor's pick · Python · MIT

## `git status` · scorecard

- **Difficulty:** Medium. Setup is quick and reviews are fast, but there's no labelled beginner issue, so you find your own bug.
- **Setup time:** about 15 minutes. Python and `uv`; installing Chromium for the browser tests is most of it.
- **Free beginner issues:** 0 of 0 ([live list](https://github.com/kalil0321/reverse-api-engineer/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 14 hours for outside PRs (median over the last 30 days)
- **Paperwork:** none. No CLA and no sign-off.
- **AI-written code:** no stated policy ([CONTRIBUTING.md](https://github.com/kalil0321/reverse-api-engineer/blob/main/CONTRIBUTING.md))

*Checked Dec 30, 04:24 UTC.*

## `git clone` · what it is

Reverse API Engineer, or `rae`, turns a website with no public API into
code you can call. You say what you want from the site, then browse it
yourself or let an AI agent do it. `rae` reads the requests behind the
pages, writes a client in your language and checks that it works.

It runs on your machine with the coding agents you already use, such as
Claude Code, Codex, Cursor or OpenCode. By default it hides credentials
it recognizes from the model, which is where a lot of the recent fixes
land.

## `tree` · where things live

- `src/reverse_api/engines/`: one folder per agent backend, such as
  `ollama/` or `opencode/`.
- `src/reverse_api/browser/`: recording a browsing session, including
  the HAR file of every request.
- `src/reverse_api/checks/` and `isolation/`: the secret scans that keep
  credentials away from the model.
- `src/reverse_api/repl/` and `cli/`: the interactive terminal app and
  the command line.
- `tests/`: one test file per area, such as `test_utils.py`.
- `website/`: the site and docs at reverseapi.dev, open to
  translations.

## `make` · build it and run the tests

From [CONTRIBUTING.md](https://github.com/kalil0321/reverse-api-engineer/blob/main/CONTRIBUTING.md),
plus the checks CI runs:

```bash
git clone https://github.com/<your-username>/reverse-api-engineer.git
cd reverse-api-engineer
git checkout -b first-pr
uv sync --all-extras
uv run playwright install chromium
uv run pytest
uv run ruff check src tests
uv run mypy src
```

CI runs `ruff`, `mypy` and `pytest` on every PR, so run all three before
you push. One contributor reported 7 tests that already fail on Windows,
so run the suite on `main` first and compare.

**Tried it:** a shallow clone took 3 seconds and 91 MB for 562 files, with
no submodules. On a recent PR, CI ran 9 checks; the slowest, the tests on
macOS, took about 5 minutes.

## `git checkout -b first-pr` · how to get your first issue

There are only four open issues and none are labelled for beginners. Two
are feature requests and one is a bug report. Most merged outside PRs
this month are fixes, not features:

1. **Use it on a real site.** Run `rae` against a site you know and watch
   what goes wrong: a crash, a confusing error, a wrong folder name.
2. **Feed a helper odd input.** Many merged PRs this month fixed small
   functions that broke on whitespace, Unicode, IPv6 addresses or
   malformed JSON.
   Today's example is one of these.
3. **Translate the docs.** A French quick-start page and a Turkish
   README were merged this month, each within hours.

Before you start, search the open PRs: 15 outside PRs are waiting, and
you don't want to send a duplicate.

## `git show` · a real first PR

[#252](https://github.com/kalil0321/reverse-api-engineer/pull/252) was
its author's first PR here. `rae` names each run's folder after your
prompt, and the helper that does it didn't trim spaces first. A prompt
with a leading space produced a folder like `_fetch_jobs`, and the empty
piece used up one of its three word slots.

The description opened with four inputs and the wrong names they gave,
so the bug was clear before any code. The fix was +15 and −1 lines in 2
files, with new cases in `tests/test_utils.py`.

The owner merged it about an hour and 45 minutes after it opened, with a
one-line thank-you and no changes asked.

**What to copy:** show the inputs that break it and what they produce,
then the fix and a test for each.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 144 PRs, all merged by the owner.
84 came from 31 outside contributors, with a median of about 14 hours
from opening to merge. A quarter merged within 3 hours; a quarter took
more than 21 hours. Two contributors sent 34 of them; the other 29 had
50 merged, with a median of about 8 hours. 24 of the 31 had just one or
two PRs merged.

Of the 104 outside PRs opened in the last 30 days, 84 have merged, 5
were closed, and 15 are still open.

The pace is new: between 10 and 23 merges a month from September to
November, then 144 so far in December.

**Bottom line:** a small, tested fix that passes CI is very likely to
merge within a day.

Rules to know before you open a PR:

- **Branch from `main`,** one change per PR.
- **Pass `ruff`, `mypy` and `pytest`:** CI runs all three.
- **Add a test** that fails without your change.
- **Use type hints and docstrings,** as CONTRIBUTING asks.
- **Getting help:** open an issue. CONTRIBUTING says questions are
  welcome there.

*Disclosure: I have one open PR here, opened Dec 29; it's not in the
numbers above or used as an example.*

## `git push` · who this repo is for

Pick `rae` if you write Python and like seeing how websites really talk
to their servers. Skip it if you want a labelled issue to yourself.

- [ ] Run `uv sync --all-extras` and the three CI checks.
- [ ] Run `rae` once on a site you use.
- [ ] Read the open PRs before you pick a fix.

## `git log --oneline` · also worth a look

- **[mitmproxy/mitmproxy](https://github.com/mitmproxy/mitmproxy)**: the
  Python proxy for inspecting HTTP traffic. 13 outside authors merged PRs
  last month, median merge about a day, but most outside PRs are still
  waiting.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
