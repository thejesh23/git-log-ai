# REA: your first PR to the reverse-engineering toolkit for AI agents

> Published Nov 30, 2026 as [git log --ai #012](https://gitlogai.substack.com/p/rea-your-first-pr-to-the-reverse). Numbers checked 2026-11-30 09:02 UTC; follow the live links for today's state.

**Today's repo: [morluto/rea](https://github.com/morluto/rea)**
483,917★ · editor's pick · TypeScript · MIT

## `git status` · scorecard

- **Difficulty:** Medium. No labelled issues, and a long PR template.
- **Setup time:** about 30 minutes. The pinned Node version and `npm ci` on a big repo.
- **Free beginner issues:** none open right now ([live list](https://github.com/morluto/rea/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee)); see below for where to start
- **Time to merge:** about 20 hours (median over the last 30 days)
- **Paperwork:** No CLA. You fill in the PR template's readiness declaration yourself.
- **AI-written code:** welcome, but a human must own and explain every line ([policy](https://github.com/morluto/rea/blob/main/CONTRIBUTING.md#pull-request-ownership-and-readiness))

*Checked Nov 30, 09:02 UTC.*

## `git clone` · what it is

REA ("Reverse Engineer Anything") connects AI agents to reverse-engineering
tools. Point your agent at an app you don't have the source for, and REA
lets it inspect native binaries, JavaScript and Electron apps, .NET
assemblies and websites, then explain how a feature works and show the
evidence behind each conclusion. It runs locally as an MCP server, and the
same tools work from your terminal.

It drives engines you may already have, such as Hopper, Ghidra and IDA. With
over 480,000 stars it's one of the most-watched repos on GitHub right now,
and a small team of maintainers reviews a steady stream of outside PRs.

## `tree` · where things live

- `src/`: one folder per tool or format: `ghidra/`, `hopper/`, `javascript/`,
  `dotnet/`, `wasm/` and about 60 more.
- `src/domain/`: format parsing with no outside tools, such as
  `tarFormat.ts`. Small, well-tested, and where today's example PR landed.
- `src/cli/`: the `rea` command-line interface.
- `src/composition/`: wiring that builds each tool's services. Leave this
  until later.
- `tests/boundary/`: tests that run whole CLI and file-system paths.
- `docs/` and `docs/readme/`: the documentation site and the README in 23
  languages.
- `website/locales/`: the website's translations, one `messages.po` per
  language.

## `make` · build it and run the tests

From the [contributing guide](https://github.com/morluto/rea/blob/main/CONTRIBUTING.md#development-setup).
The repo pins Node.js 24.22.1 in `.nvmrc` and rejects older releases of
each Node line, so use `nvm`:

```bash
git clone https://github.com/<your-username>/rea.git
cd rea
nvm use
npm ci
npm run check:fast
```

For a single test file, the guide gives:

```bash
npm run test:focused -- src/config.test.ts
```

Run `npm run build:cached` only when you need the standalone CLI or MCP
server. On Windows some source tests fail because of POSIX paths; the guide
suggests Linux or WSL.

**Tried it:** a shallow clone took 9 seconds and 179 MB for 9,936 files,
plus 5 submodules. On a recent first-time PR the project's CI ran 55 checks;
the slowest, an end-to-end run on real Apple binaries, took 19 minutes.

## `git checkout -b first-pr` · how to get your first issue

The `good first issue` label exists, but no issue carries it today, and
nobody assigns work. With about 590 open issues and 500 open PRs, the risk
isn't finding work; it's duplicating someone else's. So:

1. **Fix something you can reproduce.** Run REA on a file or app you own. The
   guide says a PR doesn't need an issue if it states the trigger. Today's
   example did exactly that.
2. **Fix a translation.** If you read one of the 23 README languages, edit
   that language's file in `docs/readme/` or its website catalog, following
   the [translation guide](https://github.com/morluto/rea/blob/main/website/locales/README.md).
3. **Search open PRs before you write code.** 8 of the 11 open
   [documentation issues](https://github.com/morluto/rea/issues?q=is%3Aissue+is%3Aopen+label%3Adocumentation)
   are already mentioned in an open PR. If yours overlaps one, the guide asks
   you to link it.
4. **Don't send cosmetic-only PRs.** The guide asks you to collect those in an
   issue. New tools and anything that launches or changes a target need a
   maintainer's scope decision first.

## `git show` · a real first PR

[#14923](https://github.com/morluto/rea/pull/14923) came from a first-time
contributor and had no issue. When GNU tar stores a file name that isn't
valid UTF-8, REA stopped reading the archive at that file and listed nothing
after it. The description gave a one-line command that builds such an
archive, the exact error REA printed, and how GNU tar, bsdtar and Python's
`tarfile` read the same archive. The fix was 50 lines across five files: the
parser, two test files and the docs page for tar archives. Two automated
reviewers found nothing to change, and the owner merged the single commit two
days after it opened.

**What to copy:** show the failure on `main`, and how other tools handle the
same input.

## `git log --author` · will your PR get merged?

In the last 30 days REA merged 80 PRs, 51 of them from 24 different authors
outside the core team. The median time from opening to merge was about 20
hours. Hundreds of PRs stay open, though, and some are closed as duplicates
when someone else's fix lands first.

**Bottom line:** a small, well-evidenced fix gets merged here within days;
check for overlap first, and mark yours ready as soon as it is.

Rules to know before you open a PR:

- **No CLA or DCO.** Titles must follow Conventional Commits, as in
  `fix(tar): read non-UTF-8 pax names`; a CI check enforces it.
- **The PR template is long.** Fill in what applies and write "not
  applicable" for the rest. List only the checks you actually ran, with
  their results.
- **AI help is welcome, with a human owner.** You must review the final diff
  and be able to explain it. The "Author readiness" boxes are yours to tick;
  the rules say an AI agent must never tick them for you.
- **Scope has hard limits.** REA won't accept DRM, licence or anti-cheat
  bypasses, or exploit automation, however the PR is framed.
- **Getting help:** the project's Discord, linked from the README.

## `git push` · who this repo is for

Pick REA if you know TypeScript and are curious about reverse engineering,
file formats or MCP tooling. It's also a good place to learn evidence-first
PR writing from maintainers who expect it. Skip it if you want a labelled
issue to start from, or a short PR template.

- [ ] Run `nvm use`, `npm ci` and `npm run check:fast` once.
- [ ] Read the PR template end to end before you write any code.
- [ ] Run REA on a file you own and note one thing it gets wrong.

## `git log --oneline` · also worth a look

- **[commons-app/apps-android-commons](https://github.com/commons-app/apps-android-commons)**:
  the Wikimedia Commons Android app, in Kotlin. 14 of 50 beginner issues
  free; median merge about a day.
- **[swiftlang/swift](https://github.com/swiftlang/swift)**: the Swift
  language and compiler. No beginner label, but 75 outside PRs merged in 30
  days, with a median of about 20 hours.
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)**: run large
  language models locally, in C/C++. 33 of 35 beginner issues free; median
  merge about 3 days.
- **[react/react-native](https://github.com/react/react-native)**: build
  mobile apps with React. 25 of 28 beginner issues free; median merge about
  2 days.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
