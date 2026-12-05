# Understand Anything: your first PR to the codebase graph plugin

> Published Dec 5, 2026 as [git log --ai #017](https://gitlogai.substack.com/p/understand-anything-your-first-pr). Numbers checked 2026-12-05 15:27 UTC; follow the live links for today's state.

**Today's repo: [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything)**
95,525★ · editor's pick · TypeScript · MIT

## `git status` · scorecard

- **Difficulty:** Hard. Setup is quick, but there's no real beginner issue, and most PRs wait months for a review.
- **Setup time:** about 10 minutes. Node.js 22 and pnpm; `pnpm install` is most of it.
- **Free beginner issues:** 1 of 1, but it's a long discussion about speed, not a task ([live list](https://github.com/Egonex-AI/Understand-Anything/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 2 days for outside PRs that do merge (median over the last 30 days)
- **Paperwork:** none. No CLA and no sign-off.
- **AI-written code:** no stated policy; the repo has a `CLAUDE.md` that tells coding agents how to build and test it ([file](https://github.com/Egonex-AI/Understand-Anything/blob/main/CLAUDE.md))

*Checked Dec 5, 15:27 UTC.*

## `git clone` · what it is

Understand Anything is a plugin for coding agents such as Claude Code,
Codex, Cursor, Copilot and Gemini CLI. Run `/understand` in a project and it
builds a knowledge graph of every file, function, class and import, then
opens a dashboard where you can click through it, search it, and follow a
guided tour of the architecture.

It works in two halves. Static analysis with tree-sitter parses the code and
works out what imports what; that part is plain TypeScript with tests. Then
LLM agents, written as Markdown prompts, add plain-English summaries and the
tour. The project started in March 2026 and has passed 95,000 stars and
8,000 forks.

## `tree` · where things live

- `understand-anything-plugin/packages/core/`: the analysis engine.
  `src/plugins/extractors/` has one file per language, such as
  `python-extractor.ts`. Most first code PRs land here.
- `packages/dashboard/`: the React dashboard, built with React Flow and
  Zustand.
- `packages/mcp/` and `packages/viewer/`: an MCP server and a standalone
  viewer for a saved graph.
- `skills/` and `agents/`: the Markdown prompts behind `/understand` and its
  pipeline of agents.
- `tests/skill/`: tests for the skill's helper scripts, such as the import
  map.
- `homepage/` and `READMEs/`: the website and eight README translations.

## `make` · build it and run the tests

From [CONTRIBUTING.md](https://github.com/Egonex-AI/Understand-Anything/blob/main/CONTRIBUTING.md).
You need Node.js 22 or newer and pnpm 10:

```bash
git clone https://github.com/<your-username>/Understand-Anything.git
cd Understand-Anything
pnpm install
pnpm --filter @understand-anything/core build
pnpm --filter @understand-anything/core test
pnpm test
```

Run both test commands: the root `pnpm test` skips the core package. Run
`pnpm lint` before you push. To try your change inside Claude Code,
`CLAUDE.md` explains how to copy the plugin into Claude Code's plugin cache.

**Tried it:** a shallow clone took 3 seconds and 57 MB for 538 files, with no
submodules. On a recent outside PR the project's CI ran 2 checks, on Ubuntu
and Windows; the slowest, Windows, took about 5 minutes.

## `git checkout -b first-pr` · how to get your first issue

There is one `good first issue`, and it's an eight-month-old question about
making `/understand` faster, with 18 comments. Most of the 140 open issues
have no label at all, and fresh reports go fast: 12 of the 15 open issues
filed since November 1 already have a PR. So:

1. **Watch for new bug reports.** Today's example was opened 40 minutes after
   the issue was filed. The best ones include a small repro in a language
   you know. Say on the issue that you're working on it.
2. **Find a gap in a language you know.** Run `/understand` on a small
   project of yours and compare the graph with the code: a missing import, or
   a test file treated as source. Recent merged fixes covered Python imports
   and Rust test modules. Note that the first run uses a lot of LLM tokens.
3. **Document your coding agent.** A recent outside PR added install steps
   for VS Code Copilot and merged in two days.

With 240 PRs open, search them before you write code; someone may already
have one.

## `git show` · a real first PR

[#807](https://github.com/Egonex-AI/Understand-Anything/pull/807) was its
author's first PR here. Someone else had reported that in Python projects,
`from pkg import submodule as alias` lost the graph's link to the submodule.
The cause: the Python extractor recorded the alias instead of the imported
name, so the resolver looked for a file named after the alias. The fix
changed 6 lines in `python-extractor.ts` and one test expectation, and added
a 35-line test built from the issue's repro that fails on `main`. The
description explained the cause in two sentences, showed a before-and-after
table, and gave the test counts. A Copilot review bot recommended approval,
the maintainer approved it with "Thanks", and it merged 16 hours after it
opened.

**What to copy:** reproduce the reported bug in a test first, and explain the
cause before the fix.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 15 PRs. Two people on the team wrote
6 of them; the other 9 came from 6 outside contributors, with a median of
about 2 days from opening to merge. The fastest took 4 hours and the slowest
about three weeks. One maintainer merged 8 of those 9.

That's the PRs that merged. Of the 49 PRs opened in the last 30 days, 12
have merged, 3 were closed, and 34 are still open. Overall 240 PRs are
open, and half of them are more than five months old.

**Bottom line:** a small fix for a freshly reported bug, with a failing test,
is very likely to merge within days. Features and big changes may wait for
months; open an issue first.

Rules to know before you open a PR:

- **Follow the PR template.** It asks for a summary, the linked issue, and how
  you tested: `pnpm lint`, both test commands, and a manual check.
- **Commit messages** use prefixes such as `fix:` and `feat:`, for example
  `fix(core): keep the submodule edge`.
- **The version bump.** The template asks user-visible changes to bump the
  version in every manifest. Today's example ticked "N/A" to avoid conflicts
  with other PRs, offered to bump it, and merged that way.
- **No stated AI policy,** but a Copilot review bot reviews PRs before the
  maintainer. Say what you tested yourself.
- **Getting help:** the project's GitHub Discussions.

*Disclosure: I've had PRs merged here, including 3 of the 9 above; none is
used as an example. Without them the median is the same.*

## `git push` · who this repo is for

Pick Understand Anything if you know TypeScript, or know a language well
enough to see where a code graph gets it wrong. It's a good place to learn
how tree-sitter and import resolution work. Skip it if you want a labelled
issue to yourself, or a quick review for a new feature.

- [ ] Run `pnpm install` and both test commands.
- [ ] Read `python-extractor.ts` and its tests, or the extractor for your language.
- [ ] Open the [live demo](https://understand-anything.com/demo/) and note one thing that confused you.

## `git log --oneline` · also worth a look

- **[swiftlang/sourcekit-lsp](https://github.com/swiftlang/sourcekit-lsp)**:
  the language server behind Swift support in editors. All 11 beginner
  issues free; median merge about 9 hours.
- **[mautic/mautic](https://github.com/mautic/mautic)**: open source
  marketing automation, in PHP. All 10 beginner issues free; median merge
  about 4 days.
- **[kiwix/kiwix-android](https://github.com/kiwix/kiwix-android)**: an
  offline Wikipedia reader for Android, in Kotlin. 3 of 6 beginner issues
  free; median merge about 4 days.
- **[elabftw/elabftw](https://github.com/elabftw/elabftw)**: an electronic
  lab notebook for research labs, in PHP. 3 of 6 beginner issues free;
  median merge about 4 days.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
