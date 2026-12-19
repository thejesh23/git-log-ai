# timm: your first PR to PyTorch Image Models

> Published Dec 19, 2026 as [git log --ai #024](https://gitlogai.substack.com/p/timm-your-first-pr-to-pytorch-image). Numbers checked 2026-12-19 18:34 UTC; follow the live links for today's state.

**Today's repo: [huggingface/pytorch-image-models](https://github.com/huggingface/pytorch-image-models)**
37,361★ · editor's pick · Python · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Medium. Reviews are fast, but there's no labelled beginner issue, and you need a bug from a real run.
- **Setup time:** about 30 minutes. Python 3.10 or newer; installing PyTorch for your machine is most of it.
- **Free beginner issues:** 0 of 0 ([live list](https://github.com/huggingface/pytorch-image-models/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about a day for outside PRs (median over the last 30 days)
- **Paperwork:** none. No CLA and no sign-off.
- **AI-written code:** allowed, but say so in the PR; `AGENTS.md` lists the agent-found fixes that get closed ([AGENTS.md](https://github.com/huggingface/pytorch-image-models/blob/main/AGENTS.md))

*Checked Dec 19, 18:34 UTC.*

## `git clone` · what it is

`timm` is a library of image models for PyTorch: ResNet, EfficientNet,
Vision Transformer, ConvNeXt, MobileNet and hundreds more, with
pretrained weights on the Hugging Face Hub. One line,
`timm.create_model('resnet50', pretrained=True)`, gives you a model ready
to fine-tune.

It also ships the scripts many people use to train and test those models:
`train.py`, `validate.py` and `inference.py`. The project started as one
person's side project and moved under the Hugging Face organization; its
original author still reviews and merges every PR.

## `tree` · where things live

- `timm/models/`: one file per model family, such as `resnet.py` or
  `vision_transformer.py`, each with its own weight-loading code.
- `timm/layers/`: shared building blocks: attention, normalization,
  position embeddings.
- `timm/data/`: datasets, transforms, augmentation and data loaders.
- `train.py`, `validate.py`, `inference.py`: the command-line scripts.
- `tests/`: one test module per area, such as `test_models.py` and
  `test_layers.py`.
- `AGENTS.md`: the rules in one page, written for AI agents but useful to
  anyone.

## `make` · build it and run the tests

From [CONTRIBUTING.md](https://github.com/huggingface/pytorch-image-models/blob/main/CONTRIBUTING.md),
after you install `torch` and `torchvision` for your system from the
PyTorch website:

```bash
git clone https://github.com/<your-username>/pytorch-image-models.git
cd pytorch-image-models
git checkout -b first-pr
python -m pip install -r requirements.txt
python -m pip install -r requirements-dev.txt
python -m pip install -e .
pytest -k "nest" -n 4 tests/
```

The full test suite covers every model and takes a few hours, so run only
the tests for your change with `-k`. There's no formatter: the style is
mostly Google's, with 120-character lines and hanging indents. Don't run
Black on existing files.

**Tried it:** a shallow clone took 2 seconds and 20 MB for 560 files, with
no submodules. On today's example PR, CI ran 19 checks on Linux; the
slowest took about 47 minutes. A first-time contributor's CI waits until
the maintainer starts it.

## `git checkout -b first-pr` · how to get your first issue

There's no `good first issue` open, and only eight open issues at all.
Outside PRs here usually start from a bug the author hit, not from an
issue:

1. **Use timm for real.** Fine-tune a model at a new image size, train
   with an unusual loader option, or run `inference.py` on your own
   checkpoint. When something fails, find the cause.
2. **Check for the same bug next door.** timm has many model families
   with similar code. If one has a bug, its neighbours often do too. The
   guide asks for one PR per root cause, with every affected site fixed
   in it.
3. **Fill a documentation gap.** CONTRIBUTING says there are "a LOT of
   gaps" in the docs, and invites you to document away.

## `git show` · a real first PR

[#2918](https://github.com/huggingface/pytorch-image-models/pull/2918)
was its author's first merged PR here. It opened with a two-line command
that failed: loading a pretrained NesT model at a 384-pixel image size
raised a size mismatch error for the position embeddings.

The description explained why. The weight-loading code could already
resize position embeddings, but it looked for key names that didn't
match the real ones, so the resize never ran. The fix was +27 and −3
lines in 2 files, including a test in `tests/test_checkpoint_loading.py`,
and it said what didn't change: loading at the default size.

CI started about 4 hours after the PR opened, and the maintainer merged
it about 9 hours after it opened, with no changes asked. The author then
fixed the same bug in another model family
([#2927](https://github.com/huggingface/pytorch-image-models/pull/2927)),
and a second contributor fixed it in six more
([#2928](https://github.com/huggingface/pytorch-image-models/pull/2928)).

**What to copy:** open with the command that fails and the error, then
explain the cause before the fix.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 34 PRs, all merged by the
maintainer. 17 came from 13 outside contributors, with a median of about
a day from opening to merge. A quarter merged within 9 hours; a quarter
took more than four days. 12 of those 13 contributors had just one or two
PRs merged.

Of the 37 outside PRs opened in the last 30 days, 16 have merged, 8 were
closed, and 13 are still open. Several of the closed ones were fixed by
the maintainer's own PR instead, with a short note saying so. The pace
varies: between 11 and 42 merges a month since July.

**Bottom line:** a fix for a bug that breaks a real training, inference
or model-loading run, with a small test, is likely to merge within days.
Edge cases that real use never hits are usually closed.

Rules to know before you open a PR:

- **Show a realistic scenario** that triggers the bug. `AGENTS.md` lists
  cases that alone aren't enough, such as unusual call orders or missing
  validation.
- **Add the smallest regression test** to the existing test module. No
  new test file for one fix.
- **Don't change outputs** of existing models, weights or public
  functions, unless that's the bug.
- **Keep the diff focused:** no reformatting of code you didn't change.
- **Getting help:** the Contributing topic in GitHub Discussions.

## `git push` · who this repo is for

Pick timm if you train or fine-tune image models with PyTorch, and you'd
rather fix the bug you hit than work around it. Skip it if you want a
labelled issue to yourself, or don't have a real use for the library yet.

- [ ] Install PyTorch, then `timm` in editable mode.
- [ ] Run the tests for one model family with `-k`.
- [ ] Read `AGENTS.md`, especially the list of fixes that get closed.

## `git log --oneline` · also worth a look

- **[huggingface/huggingface.js](https://github.com/huggingface/huggingface.js)**:
  the JavaScript libraries for the Hugging Face Hub. More than 50 outside
  authors merged PRs last month, most of them adding their own library to
  the Hub's list; median merge about 2 hours.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
