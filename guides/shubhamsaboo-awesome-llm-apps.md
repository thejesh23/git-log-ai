# Awesome LLM Apps: your first PR fixes an app that broke

> Published Dec 28, 2026 as [git log --ai #028](https://gitlogai.substack.com/p/awesome-llm-apps-your-first-pr-fixes). Numbers checked 2026-12-29 06:35 UTC; follow the live links for today's state.

**Today's repo: [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)**
149,847★ · editor's pick · Python · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Medium. There's just one open issue, so you find the bug yourself, and most apps need an API key to run.
- **Setup time:** about 15 minutes per app. Python and `uv` or `pip`; agent skills have offline tests that need no key.
- **Free beginner issues:** 0 of 0 ([live list](https://github.com/Shubhamsaboo/awesome-llm-apps/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about two and a half days for outside PRs (median over the last 30 days)
- **Paperwork:** none. No CLA and no sign-off.
- **AI-written code:** no stated policy ([CONTRIBUTING.md](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/main/CONTRIBUTING.md))

*Checked Dec 29, 06:35 UTC.*

## `git clone` · what it is

Awesome LLM Apps is a large collection of small, runnable AI apps:
chat-with-your-PDF tools, RAG tutorials, multi-agent teams, voice agents,
MCP servers and "agent skills" that coding agents can load. Each one
lives in its own folder with its own README and dependencies.

Most are Python, many of them Streamlit apps calling OpenAI, Gemini, Claude or a
local model. That's what makes them a good first target: model names get
retired, libraries change their APIs, and an app that worked last month
stops working. Someone has to notice and fix it.

## `tree` · where things live

- `starter_ai_agents/`, `advanced_ai_agents/`: single- and multi-agent
  apps, one folder each.
- `rag_tutorials/`: retrieval apps, from simple PDF chat to agentic RAG.
- `mcp_ai_agents/`, `voice_ai_agents/`, `always_on_agents/`: more app
  families, same layout.
- `agent_skills/`: skills for coding agents, each with a `SKILL.md` and
  real scripts.
- `agent_skills/evals/`: offline tests for every skill, plus lint tools.
- `ai_agent_framework_crash_course/`: step-by-step lessons for agent
  frameworks.

## `make` · build it and run the tests

There's no single build. You work in one app's folder. The quickest
start is an agent skill, because its tests run offline. From
[CONTRIBUTING.md](https://github.com/Shubhamsaboo/awesome-llm-apps/blob/main/CONTRIBUTING.md):

```bash
git clone https://github.com/<your-username>/awesome-llm-apps.git
cd awesome-llm-apps
git checkout -b first-pr
python3 agent_skills/evals/scope-creep-detector/test_scope_creep.py
python3 agent_skills/evals/tools/skill_lint.py agent_skills/scope-creep-detector --strict
python3 agent_skills/evals/tools/registry_lint.py --check
```

For an app, follow its README: usually `uv sync` or
`pip install -r requirements.txt`, an `.env` copied from `.env.example`,
then `streamlit run` on its main file. You'll need your own API key for
most of them.

**Tried it:** a shallow clone took 13 seconds and 54 MB for 1,832 files,
with no submodules. On today's example PR, CI ran one security scan,
which took 30 seconds, so run the app's or skill's tests yourself.

## `git checkout -b first-pr` · how to get your first issue

The repo has just one open issue. Outside PRs here start from a bug
the author found by running something:

1. **Run an app and fix what breaks.** Retired model IDs are the most
   common bug: many merged PRs this month moved apps off shut-down
   OpenAI, Gemini or Claude models, and made the model configurable.
   So are missing dependencies in `requirements.txt`.
2. **Break an agent skill.** Feed a skill an input its author didn't try,
   and add the failing case to its eval. No API key needed. Today's
   example is one of these.
3. **Think twice before adding a new app.** Most new submissions are
   closed: the owner turns away single-vendor tools, paid promotions and
   demos that overlap ones already in the repo.

## `git show` · a real first PR

[#1694](https://github.com/Shubhamsaboo/awesome-llm-apps/pull/1694) was
its author's first merged PR here. The scope-creep-detector skill flags
where a code change grew beyond its goal. The author found that when a
function only gained a parameter and a new function was added next to
it, the skill reported a rename that never happened.

The description showed the small diff that fooled it, explained why, and
added both examples to the skill's eval: +56 lines in 2 files.

About 6 hours later the owner asked for changes, with two concrete
cases where the fix now missed real renames. The author fixed the
matching, added both cases as checks, and replied in two sentences. It
merged about 9 hours after it opened, two hours after the fix.

**What to copy:** put the input that breaks it in the description, and
turn every case a reviewer sends you into a test.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 260 PRs, all merged by the owner.
192 came from 34 outside contributors, but two of them sent 142. The
other 32 had 50 PRs merged, with a median of about two and a half days
from opening to merge. A quarter merged within 10 hours; a quarter took
more than a week.

Leaving out those two, outside contributors opened 107 PRs in the last
30 days: 46 have merged, 57 were closed, and 4 are still open. The
closing comments are polite and specific, and 12 of the 14 most recent
closures were new apps or skills, not fixes.

The pace is new: between 13 and 37 merges a month from July to November,
then 257 so far in December, mostly from one contributor.

**Bottom line:** a small fix to an existing app or skill, with an offline
test, is likely to merge within a few days. A new app is a long shot
unless it does something the repo doesn't already cover.

Rules to know before you open a PR:

- **Keep model IDs configurable,** read from an environment variable,
  with a current default.
- **Ship `.env.example`, never `.env`,** and no API keys.
- **Add offline tests** with the model and network calls mocked, so
  reviewers can run them without keys.
- **Keep each app self-contained** in its folder, with a README that
  shows the exact setup.
- **For a skill, run the five checks** listed in CONTRIBUTING.

*Disclosure: I've had 40 PRs merged here since July, 21 of them in the
last 30 days; none are in the numbers above or used as an example.*

## `git push` · who this repo is for

Pick Awesome LLM Apps if you like running AI demos and don't mind
reading someone else's Python. Skip it if you want an issue handed to
you, or don't want to use your own API keys.

- [ ] Run one skill's eval from `agent_skills/evals/`.
- [ ] Run one app from `rag_tutorials/` with your own key.
- [ ] Read CONTRIBUTING's checklist before you open a PR.

## `git log --oneline` · also worth a look

- **[agno-agi/agno](https://github.com/agno-agi/agno)**: the Python agent
  framework several of these apps are built on. 19 outside authors
  merged PRs last month, median merge about 2 days, but most outside PRs
  are closed or still waiting.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
