# Elephant-Goldfish: your first PR to Google's agent design plugin

> Published Dec 4, 2026 as [git log --ai #016](https://gitlogai.substack.com/p/elephant-goldfish-your-first-pr-to). Numbers checked 2026-12-04 12:42 UTC; follow the live links for today's state.

**Today's repo: [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)**
24,818★ · editor's pick · Python · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Medium. Setup takes minutes, but every beginner issue is taken; small fixes need no issue.
- **Setup time:** about 10 minutes. A Python virtual environment and `pip install`; no build, no API keys.
- **Free beginner issues:** 0 of 5. All are assigned, with a PR open ([live list](https://github.com/google/elephant-goldfish-model/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 4 days for contributors outside the maintainer team (median over the last 30 days)
- **Paperwork:** CLA: sign Google's once, plus a "human contributor" tick box in every PR.
- **AI-written code:** encouraged, but no autonomous PRs; you must review every line and answer reviews yourself ([policy](https://github.com/google/elephant-goldfish-model/blob/main/AI_POLICY.md))

*Checked Dec 4, 12:42 UTC.*

## `git clone` · what it is

The Elephant-Goldfish Model (EGM) is a plugin for coding agents such as
Claude Code, Codex and Antigravity that helps you design software before
you build it. The "elephant" is your normal agent session: it remembers
your project and drafts a design document with you. The "goldfish" are
fresh reviewer agents that read only the document and the code it points
to, with none of the earlier conversation, so they catch the assumptions
you never wrote down. You make the final call.

Google released it in September 2026, and it has passed 24,000 stars. Most
of the project is Markdown: each skill and each reviewer is a carefully
written prompt, checked by a Python test suite.

## `tree` · where things live

- `skills/`: one folder per skill, such as `egm-review` and
  `egm-bootstrap`. Each has a `SKILL.md` prompt, test scenarios and a
  `TEST.md`. Most first PRs touch one of these.
- `agents/`: the reviewer personas, one Markdown file each, such as
  `design_critic.md` and `style.md`.
- `docs/`: the user guides. `docs/harnesses.md` covers each coding agent,
  and `docs/designs/` holds the project's own design documents.
- `tests/unit/`: the offline test suite: frontmatter, links, packaging.
- `scripts/`: packaging and release scripts in Python.
- `site/`: the egm.dev website, built with Astro.

## `make` · build it and run the tests

From [TESTING.md](https://github.com/google/elephant-goldfish-model/blob/main/TESTING.md).
You need Python 3.10 or newer:

```bash
git clone https://github.com/<your-username>/elephant-goldfish-model.git
cd elephant-goldfish-model
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade "pip>=25.1"
python -m pip install --group test
pytest tests/unit
```

The unit tests run offline, with no API keys or models. A few workflow tests
also need Node.js 22, and CI lints with `ruff` and `actionlint`. To try the
plugin itself, install it in your coding agent with the commands in the
README.

**Tried it:** a shallow clone took 1 second and 6 MB for 306 files, with no
submodules. On a recent outside PR the project's CI ran 18 checks; the
slowest, the project's own AI review of the PR, took about 2 minutes.

## `git checkout -b first-pr` · how to get your first issue

All five `good first issue` tickets are assigned and already have a PR.
That matters less here than usual: the contributing guide lets a small fix
(at most 100 non-test lines, and fewer than three files in `skills/` or
`agents/`) go straight to a PR, with no issue first. Good places to look:

1. **Teach a skill about your stack.** `egm-bootstrap` writes docs for an
   existing codebase and has to recognise its build files and test
   commands. If yours is missing, add it. Today's example did exactly that.
   Check the open issues first: a broader proposal for language packs is
   under discussion.
2. **Document the coding agent you use.** `docs/harnesses.md` lists each
   host and how it was verified. A recent first PR added four lines on
   installing EGM in another agent.
3. **Fix a broken link or stale sentence,** then run
   `pytest tests/unit/test_link_integrity.py`. The guide uses this as its
   own example of a first PR.

Anything bigger, such as a new skill or reviewer, starts with a feature
proposal issue and a design document, written with EGM itself.

## `git show` · a real first PR

[#409](https://github.com/google/elephant-goldfish-model/pull/409) was its
author's first PR here. On a C# repository, `egm-bootstrap` wrote a
placeholder where every test command should be, because its list of project
files had no .NET entry, even though it already treated `.cs` files as code.
The PR taught it that `.sln` and `.csproj` files mean `dotnet test`, ran
the tests per project, and counted `.razor` and `.cshtml` files as C#
too. It changed 13 lines of the skill's prompt, plus a published copy that
a test requires to match. The description listed each change and what it
deliberately left out. The project's review bot found no blocking issues, a
maintainer approved it, and it merged within a day.

**What to copy:** find a gap where a skill meets a stack you know well, and
explain each change, and each thing you left alone.

## `git log --author` · will your PR get merged?

In the last 30 days EGM merged 100 PRs, not counting dependency bots.
Four maintainers wrote 75 of them; the other 25 came from 18 outside
contributors, with a median of about 4 days from opening to merge. The
fastest took a day and the slowest about four weeks. Every PR gets a
first-pass review from the project's own bot before a maintainer looks.

**Bottom line:** a small fix within the size limits, with the CLA signed
and the box ticked, is very likely to merge within a week. Features go
through the design process and take longer.

Rules to know before you open a PR:

- **CLA.** Sign Google's at cla.developers.google.com. If you've signed it
  for another Google project, you're probably covered.
- **Tick the box.** The PR template ends with "I am a human contributor";
  without it, a bot labels the PR `unaffirmed`.
- **Mind the size limits.** Over 100 non-test lines, or three or more files
  in `skills/` or `agents/`, needs an issue and a design first. Don't split
  a feature into small PRs to get around this.
- **AI help is welcome, autopilot is not.** Don't paste a reviewer's comment
  into an LLM and its answer back into the thread.
- **Getting help:** the project's GitHub Discussions Q&A, linked from the
  guide.

## `git push` · who this repo is for

Pick EGM if you use a coding agent every day and know a language or build
system well enough to say what an agent gets wrong about it. It's also a
good place to learn how agent skills are written and tested. Skip it if you
want to write a lot of Python, or don't use a coding agent.

- [ ] Install the test dependencies and run `pytest tests/unit`.
- [ ] Install EGM in your coding agent and review one of your own READMEs with it.
- [ ] Read `skills/egm-bootstrap/SKILL.md` and check whether your stack is covered.

## `git log --oneline` · also worth a look

- **[thesysdev/openui](https://github.com/thesysdev/openui)**: an open
  standard for generative UI, in TypeScript. 9 of 13 beginner issues free;
  median merge about a day.
- **[Infisical/infisical](https://github.com/Infisical/infisical)**: an open
  source platform for managing secrets and certificates, in TypeScript. 8 of
  14 beginner issues free; median merge about 4 hours.
- **[apple/swift-nio](https://github.com/apple/swift-nio)**: Apple's
  event-driven networking framework for Swift servers. All 7 beginner issues
  free; median merge about 4 hours.
- **[nextcloud/desktop](https://github.com/nextcloud/desktop)**: the
  Nextcloud desktop sync client, in C++ and Qt. 28 of 32 beginner issues
  free; median merge about a day.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
