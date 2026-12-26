# MLflow: get an issue assigned first, then send your PR

> Published Dec 25, 2026 as [git log --ai #026](https://gitlogai.substack.com/p/mlflow-get-an-issue-assigned-first). Numbers checked 2026-12-26 07:04 UTC; follow the live links for today's state.

**Today's repo: [mlflow/mlflow](https://github.com/mlflow/mlflow)**
30,402★ · editor's pick · Python · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Medium. You need an assigned issue before any code counts.
- **Setup time:** an evening. The extras, test requirements and Docker take longest.
- **Free beginner issues:** none. No open issue carries `good first issue`.
- **Time to merge:** about 3 days (median, last 30 days, authors not marked as members)
- **Paperwork:** DCO: add a `Signed-off-by` line to every commit (`git commit -s`)
- **AI-written code:** no stated rule; the guide expects people to use coding agents ([CONTRIBUTING](https://github.com/mlflow/mlflow/blob/master/CONTRIBUTING.md))

*Checked Dec 26, 07:04 UTC.*

## `git clone` · what it is

MLflow is a platform for keeping track of machine learning work. When you
train a model, it records the settings, scores and files, so you can compare
runs and find the best one again. It also packages and serves models. For
apps built on large language models, it records each step of a request
(called tracing) and scores the answers. Data scientists and engineers use
it from Python, and it has a web interface. It is one of the best-known
tools of its kind, which makes a merged change here easy to explain.

## `tree` · where things live

- [`CONTRIBUTING.md`](https://github.com/mlflow/mlflow/blob/master/CONTRIBUTING.md): read the contribution process first. It decides whether your PR stays open.
- [`mlflow/`](https://github.com/mlflow/mlflow/tree/master/mlflow): the Python package, with one folder per area or integration.
- [`mlflow/genai/`](https://github.com/mlflow/mlflow/tree/master/mlflow/genai): tools for language model apps, including the scorers.
- [`mlflow/tracing/`](https://github.com/mlflow/mlflow/tree/master/mlflow/tracing): the code that records each step of a request.
- [`tests/`](https://github.com/mlflow/mlflow/tree/master/tests): tests, mostly in folders that match the package.
- [`dev/`](https://github.com/mlflow/mlflow/tree/master/dev): developer scripts, including the environment setup.

## `make` · build it and run the tests

Fork the repo, then follow CONTRIBUTING. It asks for Docker to be installed.
The package needs Python 3.11 or later.

```bash
git clone --recurse-submodules https://github.com/<username>/mlflow.git
cd mlflow
conda create --name mlflow-dev-env python=3.11
conda activate mlflow-dev-env
pip install -e '.[extras]'
pip install -r requirements/test-requirements.txt
pip install -e tests/resources/mlflow-test-plugin
pip install pytest
pytest tests/pyfunc
```

Prefer a script? CONTRIBUTING also describes `dev/dev-env-setup.sh`, and
GitHub Codespaces if you don't want to install anything locally. Run the
tests for the folder you changed, not everything at once. The guide warns
that running all tests in one process can run out of memory.

**Tried it:** a shallow clone took 11 seconds and 661 MB for 10,788 files,
with 1 submodule. On a recent PR, CI ran 62 checks; the slowest took about
25 minutes.

## `git checkout -b first-pr` · how to get your first issue

This is the part to get right. A
[script](https://github.com/mlflow/mlflow/blob/master/.github/workflows/auto-close-pr.js)
closes a new outside PR unless its description mentions an open issue that is
assigned to you and labelled both `ready` and `enhancement`. Databricks staff,
project members and bots are exempt.

So the order is:

1. **File a small feature request** for something you need. Say what is
   missing, why it matters and how you would build it. Use the
   [issue forms](https://github.com/mlflow/mlflow/issues/new/choose).
2. **Wait for triage.** An automated agent replies first. A maintainer adds
   `ready` if the request is reasonable, or `needs design` for big ones.
3. **Ask to be assigned** with a comment, only if you'll start it this week.
4. **Open the PR** and mention the issue, for example `Relates to #123`.

Don't count on picking up someone else's request. When checked, only 5 open
`ready` feature requests had no assignee and no linked PR, and 4 of those
were marked as needing a design.

Found a bug instead? File it with steps to reproduce. Bug fixes are done by
the MLflow team, so your contribution there is the report.

## `git show` · a real first PR

[#28970](https://github.com/mlflow/mlflow/pull/28970) was its author's first
merged PR here. They had filed
[#28956](https://github.com/mlflow/mlflow/issues/28956), asking the personal
data detector to recognise two kinds of Indian ID number. A maintainer
answered and assigned it in under 3 hours.

The PR changed 3 files, with 251 lines added, tests included. It was opt-in,
so default results stayed the same. The first review came in about 3 hours and
found a real bug: a valid number was missed when certain non-ASCII
characters came before it. The author fixed it, and the PR merged about 9
days after opening.

**What to copy:** make the new behaviour opt-in, and say in the description
what stays the same.

## `git log --author` · will your PR get merged?

Possibly, if you follow the order above. In the last 30 days the project
merged 847 pull requests. 56 of them came from 38 different authors who are
not marked as project members, though some may still work at Databricks. The
median time from opening to merge was about 3 days.

**Bottom line:** a good route for a feature you need yourself; a poor one if
you want to grab an issue and code tonight.

Rules to know before you open a PR:

- **Sign every commit** with `git commit -s`, using your real name. Unsigned
  commits can't be merged.
- **Keep the PR template.** The template says not to remove its sections.
- **Discuss big changes first:** new public APIs, REST API changes and new
  dependencies should start with a design.
- **Keep old behaviour working** where you can.
- **Questions about using MLflow** go to
  [Stack Overflow](https://stackoverflow.com/questions/tagged/mlflow), not
  the issue tracker.

## `git push` · who this repo is for

Pick MLflow if you write Python, have used it or want to, and can describe a
real need clearly. Expect to wait for a maintainer before you code. Skip it if
you have never set up a Python environment with many dependencies, or you want
a ready-made beginner task.

- [ ] Read the contribution process in CONTRIBUTING.
- [ ] Use one MLflow feature and note what is missing.
- [ ] Search existing issues, then file one small feature request.

## `git log --oneline` · also worth a look

- **[pydantic/monty](https://github.com/pydantic/monty)**: a secure Python
  sandbox written in Rust. Small compatibility fixes are welcome from
  first-timers; no beginner labels.
- **[thesysdev/openui](https://github.com/thesysdev/openui)**: a standard for
  generated user interfaces, in TypeScript. Outside PRs merge in under a day,
  but no beginner issue is free.
- **[deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)**: a distributed
  file system in C++. 6 non-member authors had PRs merged in 30 days; hard
  for a first try.
- **[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)**: a trading
  agent in Python. 14 non-member authors merged PRs in 30 days.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
