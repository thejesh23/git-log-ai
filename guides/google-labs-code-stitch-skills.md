# Stitch Skills: your first PR to Google's design skills for coding agents

> Published Dec 6, 2026 as [git log --ai #018](https://gitlogai.substack.com/p/stitch-skills-your-first-pr-to-googles). Numbers checked 2026-12-06 13:04 UTC; follow the live links for today's state.

**Today's repo: [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)**
16,872★ · editor's pick · TypeScript · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Medium. Setup takes minutes and reviews are fast, but there's no beginner issue, so you find your own bug.
- **Setup time:** about 5 minutes. Node.js and Python 3; the tests need no API key.
- **Free beginner issues:** 0 of 0. The `good first issue` label exists, but nothing open has it ([live list](https://github.com/google-labs-code/stitch-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 16 hours for outside PRs (median over the last 30 days)
- **Paperwork:** Google's CLA, signed once online. If you've signed it for another Google project, you're done.
- **AI-written code:** no stated policy. Today's example said "Codex assisted" in its bug report and merged the next day.

*Checked Dec 6, 13:04 UTC.*

## `git clone` · what it is

[Stitch](https://stitch.withgoogle.com) is Google's AI tool for designing app
screens. This repo is a set of 16 agent skills that let a coding agent such as
Claude Code, Codex, Cursor or GitHub Copilot work with Stitch: generate screens
from a prompt, turn a frontend codebase into a Stitch design, or turn a
Stitch design into React or React Native components.

Each skill is a folder with a `SKILL.md`, the Markdown instructions the agent
reads, plus helper scripts that do the exact work, such as a validator that
checks generated React code. The skills are prompts; the helper
scripts are ordinary code with ordinary tests, and that's where most outside
PRs land.

## `tree` · where things live

- `plugins/stitch-design/skills/`: skills that go from code to a design,
  such as `extract-design-md` (pull a design system out of code or a URL),
  `extract-static-html` and `upload-to-stitch`.
- `plugins/stitch-build/skills/`: skills that go from a design to code:
  `react-components`, `react-native`, `shadcn-ui` and `remotion`.
- `plugins/stitch-utilities/skills/`: prompt helpers such as
  `enhance-prompt` and `design-md`.
- `scripts/` and `tests/` inside each skill: the helper scripts and their
  `node --test` tests. The React validators keep theirs in `test/`.

## `make` · build it and run the tests

There's no build. You need Node.js (CI uses 24) and Python 3 for the
uploader's tests. The commands below are the ones CI runs:

```bash
git clone https://github.com/<your-username>/stitch-skills.git
cd stitch-skills
find plugins -name '*.test.mjs' -print0 | xargs -0 node --test
cd plugins/stitch-build/skills/react-components
npm ci && npm test
cd ../react-native
npm ci && npm test
```

To try a skill for real you need a Stitch API key (Settings → API Keys on
the Stitch site) and the README's MCP setup for your agent. You don't need
either for the tests.

**Tried it:** a shallow clone took 1 second and 1 MB for 109 files, with no
submodules. On a recent outside PR, CI ran 3 jobs on Ubuntu; each took under
15 seconds. On your first PR, GitHub waits for a maintainer to approve the
CI run, so run the tests yourself and say so in the PR.

## `git checkout -b first-pr` · how to get your first issue

There are only 10 open issues, none labelled, and half already have a PR.
Recent outside contributors found their own bugs:

1. **Find an input a helper script gets wrong.** Pick one script, such as
   `extract-live-url.mjs` or the React `validate.js`, read its tests, and
   try a valid input they don't cover. Recent merged fixes covered hex
   colors with alpha, colors inside template literals, TypeScript type
   aliases for props, and `tailwind.config.cjs` files.
2. **File the bug first, with a repro.** A one-line command that shows the
   wrong output is enough. Today's example opened its issue 8 minutes
   before the PR.
3. **Fix a docs mistake you hit while setting up.** A one-line dead-link fix
   merged in two days.

Search open and closed PRs before you start. On Dec 1, four outside PRs that
fixed the same uploader path were all closed after the maintainer fixed it
in one PR of their own.

## `git show` · a real first PR

[#135](https://github.com/google-labs-code/stitch-skills/pull/135) was its
author's first PR here. They had noticed that the helper which pulls design
tokens from a live web page handled `#000` and `#000000` but returned
nothing for valid hex colors with alpha, like `#0008`. They filed
[#134](https://github.com/google-labs-code/stitch-skills/issues/134) with a
one-line `node` command showing the wrong output and the expected values,
then opened the PR. The fix changed 8 lines in `extract-live-url.mjs` and
added 10 lines of tests. The description said the new test failed on `main`
and passed with the fix, gave the test counts, and noted one unrelated test
that also failed on an unmodified `main`. The maintainer approved it with
"Thanks", and it merged 17 hours after it opened.

**What to copy:** show the bug in one command, then prove the fix with a
test that fails on `main`. Say what you didn't test.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 23 PRs. A Google engineer on the
project wrote 5 of them; the other 18 came from 12 outside contributors, with
a median of about 16 hours from opening to merge. The fastest took under 5
hours and the slowest under 3 days. That same engineer merged all 23.

Of the 34 PRs opened in the last 30 days, 23 have merged, 6 were closed, and
5 are still open. Four of the closed ones were the duplicate uploader fixes
above.

One caution: this pace is new. The project merged 1 PR in August and none
in September, October or the first half of November, and 7 PRs from before
November are still open; the oldest is from January. Activity picked up on
Nov 18 and depends on one maintainer.

**Bottom line:** right now, a small fix with a test is very likely to merge
within a day. New skills and big changes have sat for months; open an issue
first.

Rules to know before you open a PR:

- **Sign the CLA** at cla.developers.google.com before you push. A
  `cla/google` check on the PR tells you whether it worked.
- **Commit messages** use prefixes such as `fix:` and `docs:`, often with
  the skill name, for example `fix(extract-design-md): ...`.
- **No stated AI policy.** Say what you tested yourself.
- **Not an officially supported Google product,** and not covered by
  Google's bug bounty. Report security issues as `SECURITY.md` says.

## `git push` · who this repo is for

Pick Stitch Skills if you know JavaScript and like finding edge cases. Each
helper script is small enough to read in one sitting, and a good fix is a
few lines plus a test. Skip it if you want a labelled issue to yourself.

- [ ] Run the helper tests and both `npm test` commands.
- [ ] Read one helper script and its tests, and list one input they miss.
- [ ] Sign the Google CLA.

## `git log --oneline` · also worth a look

- **[erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)**:
  an agent skill that finds and fixes AI-looking UI, in JavaScript. All 51
  beginner issues free; median merge about 2 hours.
- **[neomjs/neo](https://github.com/neomjs/neo)**: a JavaScript framework
  for multi-threaded web apps. 7 of 22 beginner issues free; median merge
  about 5 hours.
- **[jundot/omlx](https://github.com/jundot/omlx)**: an LLM inference
  server for Apple Silicon, in Python. No beginner label, but 28 outside
  authors merged PRs last month; median merge about a day.
- **[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)**:
  Chrome DevTools for coding agents, in TypeScript. No free beginner issues,
  but 17 outside authors merged PRs last month; median merge about 2 days.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
