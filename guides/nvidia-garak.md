# garak: your first PR to NVIDIA's LLM vulnerability scanner

> Published Dec 1, 2026 as [git log --ai #013](https://gitlogai.substack.com/p/garak-your-first-pr-to-nvidias-llm). Numbers checked 2026-12-01 10:57 UTC; follow the live links for today's state.

**Today's repo: [NVIDIA/garak](https://github.com/NVIDIA/garak)**
10,269★ · editor's pick · Python · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Hard. Crowded beginner issues and slow reviews, though setup is easy.
- **Setup time:** about 30 minutes. `pip` pulls in PyTorch and Transformers.
- **Free beginner issues:** 15 of 15 unassigned, but at least 12 already have an open PR ([live list](https://github.com/NVIDIA/garak/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 5 weeks (median over the last 30 days)
- **Paperwork:** DCO: add `Signed-off-by` to every commit, and a bot asks you to sign the CA/DCO on your first PR.
- **AI-written code:** allowed with disclosure; pure agent PRs are banned ([policy](https://github.com/NVIDIA/garak/blob/main/AGENTS.md))

*Checked Dec 1, 10:57 UTC.*

## `git clone` · what it is

garak is a vulnerability scanner for large language models. Point it at a
model or an LLM-powered app, and it runs a battery of attacks against it: prompt
injections, jailbreaks, encoded payloads, requests that try to leak training
data or make the model invent software packages. Then it reports which ones
got through. Its README compares it to `nmap` and Metasploit, but for LLMs.

NVIDIA maintains it, and it's free under Apache-2.0. As AI writes more code, knowing how models fail is a
useful skill, and this is one of the main open source tools for it.

## `tree` · where things live

- `garak/probes/`: the attacks, one file per family, such as `encoding.py`
  and `goodside.py`. Most new plugins land here.
- `garak/detectors/`: the code that decides whether an attack worked, such
  as `packagehallucination.py`.
- `garak/generators/`: connectors to models and APIs (OpenAI, Hugging Face,
  REST and more).
- `garak/buffs/`: transforms that rephrase or encode a probe's prompts.
- `tests/`: mirrors the package, one folder per plugin type.
- `docs/source/`: the reference docs, including `contributing.rst` and the
  plugin guides.

## `make` · build it and run the tests

From the [README](https://github.com/NVIDIA/garak/blob/main/README.md).
garak needs Python 3.11 or newer, in its own environment:

```bash
conda create --name garak "python>=3.11,<=3.14"
conda activate garak
git clone https://github.com/<your-username>/garak.git
cd garak
python -m pip install -e .
```

Run the tests with `python -m pytest tests/`, or just the file you changed.
The [contributor guide](https://github.com/NVIDIA/garak/blob/main/docs/source/contributing.rst)
also asks you to run `black --config pyproject.toml` on your files, and to
sign off every commit; `git config core.hooksPath .githooks` adds the
sign-off for you.

**Tried it:** a shallow clone took 1 second and 18 MB for 901 files, with no
submodules. On a recent first-time PR the project's CI ran 22 checks across
Linux, macOS and Windows; the slowest, a Windows build, took 39 minutes.

## `git checkout -b first-pr` · how to get your first issue

garak has 15 `good first issue` tickets and nobody is assigned to any of
them. That's misleading: at least 12 already have an open PR, and most have
several people asking to take them. The repo's own rules for contributors
say what to pick instead:

1. **Skip anything labelled `needs-triage` or `for maintainers`.** They
   aren't ready for outside work.
2. **Prefer `bug-verified` bugs.** For an unverified bug, post a failing test
   case on the issue first.
3. **Check for duplicates before you code.** The project's `AGENTS.md` lists
   the exact searches: the issue's comments, and open PRs that mention it.
4. **Don't send one-line busywork.** A single typo or style fix is unwelcome
   on its own; bundle it with real work.

In practice, the fastest way in is a bug you find yourself, with a test that
fails on `main`. That's exactly how today's example started.

## `git show` · a real first PR

[#2415](https://github.com/NVIDIA/garak/pull/2415) began as an issue its
author filed the same day: garak's package-hallucination detector flagged
real Python packages, such as `typing_extensions`, as invented, because it
looked up the import name instead of the name on PyPI. The issue included a
short script that showed the false alarms. The fix was 25 lines in two files,
most of them a new test that fails on `main`. The description listed the
searches that ruled out duplicates, the commands run with their results, and
a plain statement of how AI helped. One maintainer approved it with "Seems
fine to me", and it merged two days after opening.

**What to copy:** reproduce the bug in a few lines, and say what you
searched so reviewers know it isn't a duplicate.

## `git log --author` · will your PR get merged?

In the last 30 days garak merged 29 PRs, 18 of them from 17 different
authors outside the core team. The median time from opening to merge was
about 5 weeks. Small, well-tested fixes can be much faster, as the PR above
shows; new probes and detectors take longer to review.

**Bottom line:** a focused bug fix with a failing test can merge within days
here; picking a crowded beginner issue usually means waiting behind others.

Rules to know before you open a PR:

- **DCO, not a CLA.** Every commit needs a `Signed-off-by` line, and a bot
  asks you to sign the project's CA/DCO on your first PR.
- **The AI policy is strict.** A human must review every changed line and
  run the tests. AI-assisted PRs must say so, list the tests run, and
  explain why they aren't duplicates. Breaking the rules can get you banned.
- **Mind the content.** Only responsibly disclosed vulnerabilities belong in
  garak; read OWASP's disclosure guide before contributing a probe.
- **Getting help:** GitHub Discussions or the project's Discord, both linked
  from the contributor guide.

## `git push` · who this repo is for

Pick garak if you know Python and want to learn how LLMs fail, a skill more
teams need every month. It's also a good place to practise the AI-assisted,
fully disclosed PR that many projects now expect. Skip it if you want a
labelled issue to yourself, or a merge this week for a new feature.

- [ ] Install garak from source and run `python -m pytest tests/detectors`.
- [ ] Read `AGENTS.md` and `docs/source/contributing.rst` once, end to end.
- [ ] Run `python3 -m garak --target_type test --spec probes.encoding` and read the report.

## `git log --oneline` · also worth a look

- **[mozilla-mobile/firefox-ios](https://github.com/mozilla-mobile/firefox-ios)**:
  Firefox for iPhone and iPad, in Swift. 6 of 18 beginner issues free;
  median merge about a day.
- **[home-assistant/android](https://github.com/home-assistant/android)**:
  the Home Assistant companion app, in Kotlin. All 22 beginner issues free;
  median merge about 5 days.
- **[ChurchCRM/CRM](https://github.com/ChurchCRM/CRM)**: free church
  management software, in PHP. 26 of 33 beginner issues free; median merge
  about 3 hours.
- **[getsentry/sentry-java](https://github.com/getsentry/sentry-java)**:
  Sentry's error-tracking SDK for Java and Android, in Kotlin. 7 of 8
  beginner issues free; median merge about a day and a half.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
