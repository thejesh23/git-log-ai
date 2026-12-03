# CPython: your first PR to Python itself

> Published Dec 3, 2026 as [git log --ai #015](https://gitlogai.substack.com/p/cpython-your-first-pr-to-python-itself). Numbers checked 2026-12-03 13:05 UTC; follow the live links for today's state.

**Today's repo: [python/cpython](https://github.com/python/cpython)**
78,227★ · editor's pick · Python and C · PSF License

## `git status` · scorecard

- **Difficulty:** Medium. A big C build and volunteer reviews, but docs fixes need no issue at all.
- **Setup time:** about 20 minutes. The first `./configure` and `make` are most of it.
- **Free beginner issues:** 56 of 63 `easy` issues are unassigned, but only 11 have no open PR ([live list](https://github.com/python/cpython/issues?q=is%3Aissue+is%3Aopen+label%3A%22easy%22+no%3Aassignee))
- **Time to merge:** about 4 days for contributors outside the core team (median over the last 30 days)
- **Paperwork:** CLA: sign the PSF's once, when a bot asks on your first PR.
- **AI-written code:** allowed if you review it and can explain it in your own words; disclosure is appreciated ([policy](https://devguide.python.org/getting-started/ai-tools/))

*Checked Dec 3, 13:05 UTC.*

## `git clone` · what it is

CPython is Python: the interpreter you run when you type `python`, plus the
standard library that comes with it. The interpreter and the built-in types
are written in C, but most of the standard library (`json`, `pathlib`,
`asyncio`, `tarfile` and hundreds more) is plain Python you can read today.

That's what makes it a good first target. You don't need to know C to fix a
bug in `shutil` or a confusing sentence on docs.python.org, and every Python
developer in the world runs what you change.

## `tree` · where things live

- `Lib/`: the standard library, written in Python. Most first code PRs
  land here.
- `Lib/test/`: the test suite, one file or folder per module, such as
  `test_json`.
- `Doc/`: the documentation in reStructuredText, the source of
  docs.python.org. Typo fixes here need no issue.
- `Misc/NEWS.d/`: one short file per change, which becomes the changelog.
- `Modules/` and `Objects/`: C code for extension modules and built-in
  types such as `dict` and `str`.
- `Python/` and `Parser/`: the compiler and interpreter core. Leave these
  until later.

## `make` · build it and run the tests

From the [Developer's Guide](https://devguide.python.org/getting-started/setup-building/).
On Linux or macOS you need Git and a C compiler (on a Mac,
`xcode-select --install`):

```bash
git clone https://github.com/<your-username>/cpython.git
cd cpython
git remote add upstream https://github.com/python/cpython.git
./configure --with-pydebug
make -s -j8
./python -m test test_json
```

On macOS the built binary is `./python.exe`, and `brew bundle --file=Misc/Brewfile`
installs the libraries for the optional modules. Windows uses
`PCbuild\build.bat`; the guide covers it. Run `make patchcheck` before you
commit.

**Tried it:** a shallow clone took 5 seconds and 172 MB for 5,789 files, with
no submodules. On a recent first-time PR the project's CI ran 60 checks
across Linux, macOS, Windows, iOS and sanitizers; the slowest, a Windows
build, took 38 minutes.

## `git checkout -b first-pr` · how to get your first issue

CPython doesn't assign issues, and its `easy` label is crowded: 52 of the 63
`easy` issues already have an open PR, and most of the rest are old feature
requests that still need agreement. There are better ways in:

1. **Fix the docs.** The guide welcomes small typo and wording fixes in
   `Doc/` without an issue. A docs PR from a first-timer merged in about 4
   hours today. Keep it small; large typo sweeps get closed.
2. **Fix a bug you can reproduce.** Look for `type-bug` issues in a module
   you use, write a test that fails on `main`, then make it pass. Today's
   example didn't carry the `easy` label.
3. **Check for duplicates first.** Search the issue's comments and open PRs
   before you write code. If someone already has a PR, review it instead.

Don't open AI-generated issues: the project's `AGENTS.md` asks for that
explicitly.

## `git show` · a real first PR

[#161790](https://github.com/python/cpython/pull/161790) fixed a bug that
had been open for a year: in the new REPL, text typed in reply to `input()`
was syntax-highlighted as if it were Python code. The fix was one line. It
wrapped the `input()` read in a context manager the REPL already had for
switching colour off. A 10-line test checked that the highlighter stays off
during `input()` and comes back for the next prompt, and a two-line NEWS
entry described the change. The description said plainly that an AI
assistant helped and that the author had reviewed it. Two reviewers
approved it, and it merged the same day it was opened. A maintainer chose
not to backport it, in case someone relied on the old behaviour.

**What to copy:** reuse what the code already has, and add the test that
proves the bug is gone.

## `git log --author` · will your PR get merged?

In the last 30 days CPython merged 648 PRs, not counting the bot's
automatic backports. 356 of them came from 134 people outside the core
team, and their median time to merge was about 4 days. Core developers'
own PRs took about 11 hours. Reviews are volunteer time: the contributing
guide says to ask on Discourse if nobody has reviewed yours in a month.

**Bottom line:** a small docs fix or a tested bug fix is very likely to be
merged here; new features need agreement on the issue first.

Rules to know before you open a PR:

- **CLA.** Sign the PSF Contributor Agreement when `python-cla-bot`
  comments on your first PR. It covers every later PR too.
- **Title and NEWS.** Titles start with the issue number, like
  `gh-141998: Do not syntax highlight ...`. Code changes need a NEWS entry,
  made with `blurb add` or the blurb-it web tool; docs and test changes
  don't.
- **Don't force-push during review.** PRs are squashed when they merge.
- **AI help is fine,** but you must review every line and be able to explain
  it. Maintainers can label a PR `AI-needs-explanation`, and repeatedly
  unproductive contributors can be blocked.
- **Getting help:** [discuss.python.org](https://discuss.python.org/), and
  the [Developer's Guide](https://devguide.python.org/).

## `git push` · who this repo is for

Pick CPython if you write Python and want to contribute to the language
itself. Reading the standard library is one of the best ways to get better
at Python, and you can do it without knowing C. Skip it if you want a
labelled issue to yourself, or a merge within hours.

- [ ] Build CPython and run `./python -m test` on a module you use.
- [ ] Read the guide's [lifecycle of a pull request](https://devguide.python.org/getting-started/pull-request-lifecycle/) once.
- [ ] Find one sentence on docs.python.org that confused you, and fix it.

## `git log --oneline` · also worth a look

- **[gfx-rs/wgpu](https://github.com/gfx-rs/wgpu)**: a cross-platform
  graphics API in pure Rust, used by Firefox and Deno. 5 of 7 beginner
  issues free; median merge about 9 days.
- **[apache/iggy](https://github.com/apache/iggy)**: a fast message
  streaming platform in Rust, with SDKs in Go and other languages. 2 of 39
  beginner issues free; median merge about 4 days.
- **[toeverything/AFFiNE](https://github.com/toeverything/AFFiNE)**: an
  open source knowledge base, a mix of Notion and Miro, in TypeScript. 1 of
  1 beginner issue free; median merge about a day.
- **[swiftlang/swift](https://github.com/swiftlang/swift)**: the Swift
  language and compiler. No beginner label, but 34 outside authors merged
  PRs last month; median merge about a day.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
