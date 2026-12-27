# Freefall: your fix lands as a co-author, not a merge

> Published Dec 27, 2026 as [git log --ai #027](https://gitlogai.substack.com/p/freefall-your-fix-lands-as-a-co-author). Numbers checked 2026-12-27 12:23 UTC; follow the live links for today's state.

**Today's repo: [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)**
44,981★ · editor's pick · Python · MIT

## `git status` · scorecard

- **Difficulty:** Medium. Easy tests, heavy competition and a lot of proof to attach.
- **Setup time:** about 15 minutes for the Python tests. The Mac app takes longer.
- **Free beginner issues:** none in practice: all 14 `good first issue` items already have an open PR ([live list](https://github.com/walidboulanouar/freefall/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** outside PRs are ported, not merged (see below)
- **Paperwork:** CONTRIBUTING mentions no CLA and no sign-off
- **AI-written code:** expected, and you must attach every prompt you sent ([CONTRIBUTING](https://github.com/walidboulanouar/freefall/blob/main/CONTRIBUTING.md))

*Checked Dec 27, 12:23 UTC.*

## `git clone` · what it is

Freefall is a voice and screen agent. You say or type what you want, such as
"open Calculator", and it moves the mouse and types for you. It runs on macOS,
with Windows and Linux versions in preview, and works with models from OpenAI,
Anthropic, Google and others, or one running on your own machine. A Python
"brain" plans the steps, a safety gate checks them, and a native app carries
them out. The repo is new: it was created on December 15, so it was 12 days
old when checked.

## `tree` · where things live

- [`src/freefall/`](https://github.com/walidboulanouar/freefall/tree/main/src/freefall): the Python brain. Start here.
- [`src/freefall/providers/`](https://github.com/walidboulanouar/freefall/tree/main/src/freefall/providers): one adapter for each model company.
- [`tests/`](https://github.com/walidboulanouar/freefall/tree/main/tests): tests that run offline, with no real screen or input.
- [`app/`](https://github.com/walidboulanouar/freefall/tree/main/app): the Swift app for the Mac.
- [`clients/`](https://github.com/walidboulanouar/freefall/tree/main/clients): the Windows and Linux clients, written in Rust.
- [`protocol/`](https://github.com/walidboulanouar/freefall/tree/main/protocol): the messages the brain and the apps exchange.

## `make` · build it and run the tests

The Python setup from
[CONTRIBUTING](https://github.com/walidboulanouar/freefall/blob/main/CONTRIBUTING.md),
after cloning. It uses `uv`, a Python package tool:

```bash
git clone https://github.com/walidboulanouar/freefall && cd freefall
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -e ".[dev]"
.venv/bin/python -m pytest
```

`make demo` runs a scripted dry run with no API key. The full merge gate is
`make ci`, which also checks the Rust, Swift and security parts.

**Tried it:** a shallow clone took 2 seconds and 58 MB for 1,398 files, with
no submodules. We did not install or run anything.

## `git checkout -b first-pr` · how to get your first issue

Don't start with the beginner list: each item already has at least one open
PR referring to it, and some have eight. CONTRIBUTING gives newcomers a different route:

1. **Find a real problem.** A bug you can repeat, a safety gap, or a measured
   speed or accuracy gain. Search open issues and PRs first.
2. **Open an issue** with the bottleneck and the approach you propose, only if
   you'll start it this week.
3. **Wait for the `go` label.** The guide calls this the surest way to a PR
   they take. Be ready to wait: only one issue carried `go` when checked, and
   the maintainer had opened it.

No code yet? The README says the Windows and Linux previews need more testing
on real machines, and asks you to report what you find.

Be careful with the app itself. By default it sends your whole screen to the
model you pick, and in some modes it controls your mouse and keyboard. Start
with the tests and the dry run, and read
[SECURITY.md](https://github.com/walidboulanouar/freefall/blob/main/SECURITY.md)
before you install it.

## `git show` · a real first PR

[#854](https://github.com/walidboulanouar/freefall/pull/854) was its author's
first PR here. They had filed
[#853](https://github.com/walidboulanouar/freefall/issues/853), with before
and after screenshots: the Mac menu could open partly off the screen.

The PR changed 3 files, with 128 lines added. Another user tested it on a
notched MacBook and reported back. About 6 hours after it opened, the fix was
on `main` in the maintainer's
[own commit](https://github.com/walidboulanouar/freefall/commit/6066e577444ff92e4ec599dcc36925b476e09cd6),
with the author named as co-author. The maintainer then closed the PR, said
its approach was the core of the fix, and listed what they had added.

This was on December 16, before the current proof rules.

**What to copy:** show the bug with pictures, and list exactly how you tested.

## `git log --author` · will your PR get merged?

No, but it can still ship. Outside PRs were merged directly on December 15, 16
of them. Since then the maintainer copies the changes they want into their own
commits. Of their 62 commits from December 16, 37 name at least one outside
co-author. At least 64 outside PRs from 29 authors are named in those commits
with the author credited, half of them within about three and a half hours of
opening. Most PRs are not in that group: when checked, 1,889 were open and 786
had been closed without a merge.

**Bottom line:** a small, well-proven fix for a real bug has a chance; a
feature nobody asked for probably does not.

Since December 25 a bot checks each new PR description. You need:

- **Your agent log:** every prompt and message. Remove keys and personal data
  first, because it is public.
- **A demo video** of the problem, the fix and the tests.
- **A test that fails on `main`** and passes with your change.
- **The impact and the commands** to reproduce your numbers.
- **A Mac recording** if you touch the Mac app.

A required section still missing 72 hours after the bot's comment gets the
PR closed. The guide also says not to
touch release, signing or CI files, and leaves safety and permission code to
maintainers unless an issue invited the change.

## `git push` · who this repo is for

Pick Freefall if you write Python or Swift, can prove a bug with a test, and
are happy to be credited as co-author and not see a purple "Merged" badge.
Skip it if you want an uncontested beginner task or a merged PR on your
profile.

- [ ] Run the Python tests and `make demo`.
- [ ] Read "What a PR needs" in CONTRIBUTING.
- [ ] Find one repeatable bug, search for it, then open an issue.

## `git log --oneline` · also worth a look

- **[ChurchCRM/CRM](https://github.com/ChurchCRM/CRM)**: church management
  software in PHP. More than a dozen beginner issues with no open PR; one
  maintainer does the merging.
- **[LibreSign/libresign](https://github.com/LibreSign/libresign)**: document
  signing for Nextcloud. 2 beginner issues with no open PR.
- **[apple/swift-nio](https://github.com/apple/swift-nio)**: networking
  building blocks in Swift. 2 beginner issues with no open PR, but reviews can
  take more than a week.
- **[pydantic/monty](https://github.com/pydantic/monty)**: a secure Python
  sandbox in Rust. Small compatibility fixes are welcome from first-timers.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
