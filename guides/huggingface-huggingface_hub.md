# huggingface_hub: your first PR to the Hugging Face client

> Published Dec 18, 2026 as [git log --ai #023](https://gitlogai.substack.com/p/huggingface_hub-your-first-pr-to). Numbers checked 2026-12-18 17:00 UTC; follow the live links for today's state.

**Today's repo: [huggingface/huggingface_hub](https://github.com/huggingface/huggingface_hub)**
4,154★ · editor's pick · Python · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Medium. Setup is quick, but there's no free beginner issue, and the maintainers close PRs they didn't agree to first.
- **Setup time:** about 15 minutes. Python 3.10 or newer and `uv`; installing the dev extras is most of it.
- **Free beginner issues:** 0 of 1 ([live list](https://github.com/huggingface/huggingface_hub/issues?q=is%3Aissue+is%3Aopen+label%3A%22easy%22+no%3Aassignee))
- **Time to merge:** about 2 days for outside PRs (median over the last 30 days)
- **Paperwork:** no CLA and no sign-off, but every bug PR must say how the bug was found.
- **AI-written code:** allowed if you can explain it; run agents from the repo root so they read `AGENTS.md` ([CONTRIBUTING.md](https://github.com/huggingface/huggingface_hub/blob/main/CONTRIBUTING.md))

*Checked Dec 18, 17:00 UTC.*

## `git clone` · what it is

`huggingface_hub` is the Python library that talks to the Hugging Face
Hub. When `transformers`, `diffusers` or `datasets` downloads a model or
a dataset, this library does the work: the download, the local cache, the
login token and the upload.

It also ships the `hf` command line, an `InferenceClient` that calls more
than 20 hosted model providers through one API, and clients for newer Hub
features such as Jobs, Spaces and storage Buckets. The star count is
modest for a library that nearly every Hugging Face user installs.

## `tree` · where things live

- `src/huggingface_hub/hf_api.py`: the `HfApi` class, about 11,000
  lines. Most Hub operations live here.
- `src/huggingface_hub/file_download.py`: `hf_hub_download` and the
  cache.
- `src/huggingface_hub/cli/`: the `hf` command, one file per command
  group.
- `src/huggingface_hub/inference/`: `InferenceClient` and one adapter per
  provider. The `_generated/` folder and the async client are generated:
  don't edit them by hand.
- `tests/`: one test file per module, run with `pytest`.
- `AGENTS.md`: a one-page map of the code, written for AI agents and
  useful to anyone.

## `make` · build it and run the tests

From [CONTRIBUTING.md](https://github.com/huggingface/huggingface_hub/blob/main/CONTRIBUTING.md):

```bash
git clone https://github.com/<your-username>/huggingface_hub.git
cd huggingface_hub
git checkout -b first-pr
uv venv .venv
source .venv/bin/activate
uv pip install -e ".[dev]"
make style
make quality
pytest tests/test_buckets.py
```

`make style` formats the code and regenerates the generated files;
`make quality` checks formatting, lint and types without changing
anything. Run both before every commit. The full test suite is slow and
many tests need the network, so run the file you touched. On Windows, the
guide recommends WSL.

**Tried it:** a shallow clone took 1 second and 9 MB for 406 files, with
no submodules. On a recent PR, CI ran 27 checks on Ubuntu and Windows;
the slowest took about 4 minutes.

## `git checkout -b first-pr` · how to get your first issue

There's no `good first issue` open, and the one `easy` issue is taken.
The guide is blunt: the maintainers prefer to write most code changes
themselves, and PRs are welcome for docs, typos and changes agreed on an
issue first. So the way in is an issue:

1. **Report a bug you really hit.** Use the library on your own project.
   When something breaks, open an issue with a snippet that reproduces it
   in under 30 seconds and the output of `hf env`. If the maintainer
   agrees it's a bug, offer to fix it.
2. **Claim a fresh bug report.** Watch new issues. Reproduce the bug on
   `main`, comment with what you found and the fix you'd make, and wait
   for a maintainer to agree on the scope. Move quickly: on today's
   example issue, three people offered to fix it.
3. **Fix docs that are wrong.** A broken link or an example that fails
   when you run it is welcome. A reworded sentence on its own is not: the
   maintainer closes those.

## `git show` · a real first PR

[#5577](https://github.com/huggingface/huggingface_hub/pull/5577) was its
author's first merged PR here. A user had reported in
[#5535](https://github.com/huggingface/huggingface_hub/issues/5535) that
`hf buckets sync --delete --exclude .venv/` still planned to delete the
`.venv/` folder: bucket filters didn't turn `dir/` into `dir/*` the way
the rest of the library does.

The author commented on the issue first: they had reproduced it with a
dry run and named the one-function fix. The reporter said go ahead, and
the maintainer confirmed the bug and the scope. Then came a PR of +19 and
−5 lines in 2 files, with new cases in the existing test table.

The maintainer approved it with "exactly the scope we discussed", with no
changes asked. It merged about 5 hours after it opened, and shipped in
release v2.7.0 the same day.

**What to copy:** agree the fix on the issue, then send exactly that fix,
with a test.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 153 PRs; one maintainer merged
141 of them. 53 came from 42 outside contributors, with a median of about
2 days from opening to merge. A quarter merged within 18 hours; a quarter
took more than a week. 39 of those contributors had just one or two PRs
merged.

But many outside PRs are closed. Of the 87 opened in the last 30 days, 35
have merged, 45 were closed, and 7 are still open. The closing comments
are short: "not relevant", "no real use case mentioned", or superseded by
another PR. The pace is steady, with 52 to 129 merges in every month since
July, and a release almost every week.

**Bottom line:** a small fix for a bug someone really hit, agreed on the
issue, is likely to merge within days. Theoretical edge cases, rewordings
and unasked-for features are usually closed within a day or two.

Rules to know before you open a PR:

- **Open an issue first** for anything bigger than a docs fix.
- **Say how you found the bug:** while using the library (describe the
  use case), or by reading the code. Fixes found only by reading the code,
  or by an AI tool, are usually closed.
- **Run `make style` and `make quality`** before you push.
- **Add tests.** The checklist says "No quality testing = no merge."
- **Getting help:** ask on the issue. That's where the maintainer agrees
  the scope.

## `git push` · who this repo is for

Pick `huggingface_hub` if you use Hugging Face models or datasets from
Python, and you'd rather fix the bug you just hit than work around it.
Skip it if you want a labelled issue to yourself, or want to add a
feature.

- [ ] Set up the `.venv` and run `make quality`.
- [ ] Read `AGENTS.md` and the "Open an issue first" part of the guide.
- [ ] Run `hf env`, so it's ready for your first bug report.

## `git log --oneline` · also worth a look

- **[huggingface/peft](https://github.com/huggingface/peft)**: the
  Hugging Face library for fine-tuning big models cheaply. One
  `good first issue` open; 27 outside authors merged PRs last month,
  median merge about 5 days.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
