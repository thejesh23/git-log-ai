# OpenVINO: how to land your first PR in Intel's AI inference toolkit

> Published Nov 29, 2026 as [git log --ai #002](https://gitlogai.substack.com/p/openvino-how-to-land-your-first-pr). Numbers checked 2026-11-29 09:39 UTC; follow the live links for today's state.

**Today's repo: [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)**
13,058★ · +113 stars on Nov 28 (GitHub trending) · C++ and Python · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Hard. A big C++ build, and you'll wait for an issue.
- **Setup time:** an evening. The full build pulls in 30 submodules.
- **Free beginner issues:** 0 of 36 ([live list](https://github.com/openvinotoolkit/openvino/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 7 days (median over the last 30 days)
- **Paperwork:** No CLA
- **AI-written code:** allowed if you disclose it and can explain every line ([policy](https://github.com/openvinotoolkit/openvino/blob/master/AI_USAGE_POLICY.md))

*Checked Nov 29, 09:39 UTC.*

## `git clone` · what it is

OpenVINO is Intel's open source toolkit for running trained AI models fast on
ordinary hardware: CPUs, integrated GPUs, and NPUs. You hand it a model from
PyTorch, ONNX, TensorFlow, or PaddlePaddle. It converts the model into its own
format, optimises it, and runs it through a plugin for each kind of device.

That design is good news for newcomers. The code splits into clear parts
(converters, core, device plugins, language bindings), so you can make a
useful change in one corner without understanding the whole thing.

## `tree` · where things live

- `src/frontends/pytorch/`: turns PyTorch operations into OpenVINO ones. Most
  beginner issues live here.
- `tests/layer_tests/pytorch_tests/`: Python tests, one file per operation
  (`test_flip.py` and 224 others). You copy one of these for your change.
- `src/bindings/python/`: the Python API. Good if you'd rather not write C++.
- `src/core/`: the model graph and operation definitions.
- `src/plugins/`: one folder per device (`intel_cpu`, `intel_gpu`,
  `intel_npu`, …). Leave this until later.
- `docs/dev/`: developer docs, including build guides for every OS.

## `make` · build it and run the tests

From the [Linux build guide](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_linux.md).
You need CMake 3.26+, GCC 10+, and Python 3.11–3.15. There are separate guides
for [macOS on Apple silicon](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_mac_arm.md)
and [Windows](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build_windows.md).

```bash
git clone https://github.com/openvinotoolkit/openvino.git
cd openvino
git submodule update --init --recursive
sudo ./install_build_dependencies.sh
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
cmake --build . --parallel
```

It's a large C++ project, so expect the first build to take a while. After
that, the PyTorch converter's tests run from the `tests` folder (set up the
environment with the [layer tests README](https://github.com/openvinotoolkit/openvino/blob/master/tests/layer_tests/README.md)
first):

```bash
python -m pytest layer_tests/pytorch_tests
```

**Tried it:** a shallow clone took 12 seconds and 428 MB for 19,459 files,
before the 30 submodules. On a recent outside PR the project's CI ran 83
checks; the slowest, a GPU test job, took 55 minutes.

## `git checkout -b first-pr` · how to get your first issue

OpenVINO runs a dedicated [Good First Issues board](https://github.com/orgs/openvinotoolkit/projects/3).
To claim one, you comment `.take` on the issue and a bot assigns it to you.
If someone already has it, the bot says so.

The honest state today: **all 36 open `good first issue` tickets are
assigned.** New ones go fast. [#40296](https://github.com/openvinotoolkit/openvino/issues/40296)
was opened at 14:20 UTC on Nov 25 and claimed at 16:15 the same day. So:

1. **Learn the pattern before an issue appears.** The most common beginner
   task is "Support aten::*something*": teach the PyTorch converter one more
   operation. The [frontend README](https://github.com/openvinotoolkit/openvino/blob/master/src/frontends/pytorch/README.md)
   explains it. You write a translator in `src/frontends/pytorch/src/op/`,
   register it in `op_table.cpp`, and add a layer test. Read
   [`flip.cpp`](https://github.com/openvinotoolkit/openvino/blob/master/src/frontends/pytorch/src/op/flip.cpp)
   next to [`test_flip.py`](https://github.com/openvinotoolkit/openvino/blob/master/tests/layer_tests/pytorch_tests/test_flip.py)
   to see a complete example.
2. **Bookmark the filter for free issues:**
   [open, `good first issue`, no assignee](https://github.com/openvinotoolkit/openvino/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee).
   When it isn't empty, `.take` one issue, and only if you'll start it that
   week.
3. **Ask about stale claims, politely.** Some assigned issues haven't been
   updated in months; [#21177](https://github.com/openvinotoolkit/openvino/issues/21177)
   was last touched on Feb 27. A short comment asking whether it's still in
   progress is fine. Reassigning it is the maintainers' call.
4. **No code required:** the [docs guide](https://github.com/openvinotoolkit/openvino/blob/master/CONTRIBUTING_DOCS.md)
   explains how to fix or improve the documentation, which lives in the same
   repo.

## `git show` · a real first PR

[#40113](https://github.com/openvinotoolkit/openvino/pull/40113) is the first
PR a new contributor got merged here, on Nov 27. It fixed a memory bug that
another user had reported: 188 lines added across four files, two of them
tests. The first review came after four days. Then it moved fast: three
rounds of comments in two days, each answered the same day, approval on day
six, merge on day eight. A maintainer had to start Intel's internal CI by
hand, and its logs aren't visible from outside, so the author asked what
failed.

**What to copy:** tests next to the fix, same-day replies, and asking when you
can't see a CI log.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 78 PRs from at least 48 different
authors. The median time from opening to merge was about 7 days (168 hours).
Some of those authors are probably Intel staff whose org membership is
private, so don't read it as 48 volunteers. Still, it shows a steady flow of
PRs from people outside the core team.

**Bottom line:** outside PRs do get merged here, in about a week, as long as you
can explain every line.

Rules to know before you open a PR:

- **No CLA.** Your contribution is licensed under the repo's Apache-2.0
  licence. Follow the [PR guidelines](https://github.com/openvinotoolkit/openvino/blob/master/CONTRIBUTING_PR.md)
  and link the issue your PR fixes.
- **AI tools are allowed, with conditions.** The [AI Usage Policy](https://github.com/openvinotoolkit/openvino/blob/master/AI_USAGE_POLICY.md)
  says you must understand and test every line, and disclose significant AI
  help in the PR description. It also gives a three-line disclosure template.
  Code you can't explain may be closed straight away.
- **Getting help:** each good first issue names contact people, and the
  [Intel DevHub Discord](https://discord.gg/7pVRxUwdWG) has a channel for good
  first issue questions.

## `git push` · who this repo is for

Pick OpenVINO if you know some C++ and Python, or want to learn how deep
learning models actually execute. The PyTorch converter work teaches you both
frameworks' internals in small, testable pieces. Skip it if you only have a
weekend, a slow laptop, or no patience for a big build: the setup alone is an
evening. Expect to wait for an issue rather than grab one today.

- [ ] Build OpenVINO once and run `test_flip.py` on its own.
- [ ] Read `flip.cpp` and write down what each line does.
- [ ] Bookmark the free-issues filter and join the Discord channel.

## `git log --oneline` · also trending today

- **[nginx/nginx](https://github.com/nginx/nginx)**: the web server, in C. 2 of
  its 12 beginner issues are unassigned. Expect about 12 days to merge, and you
  must sign F5's CLA.
- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)**: an open
  source agent for CI/CD reliability, in Python. Median merge is 9 hours.
  AI-assisted PRs must confirm you reviewed every line.
- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)**:
  agent skills for Google's Stitch MCP server, in TypeScript. 11 PRs merged in
  30 days from 9 authors. Needs the Google CLA.
- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)**: train a 64M
  LLM from scratch in two hours, in Python. Median merge is 5 hours, but there's
  no CONTRIBUTING guide and many issues are in Chinese.

---

*git log --ai: two open source repos a day, and how to make your first
contribution to each. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
