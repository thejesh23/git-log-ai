# OpenCodeReview: your first PR to Alibaba's AI code reviewer

> Published Dec 2, 2026 as [git log --ai #014](https://gitlogai.substack.com/p/opencodereview-your-first-pr-to-alibabas). Numbers checked 2026-12-02 11:28 UTC; follow the live links for today's state.

**Today's repo: [alibaba/open-code-review](https://github.com/alibaba/open-code-review)**
57,831★ · editor's pick · Go · Apache-2.0

## `git status` · scorecard

- **Difficulty:** Easy. A Go build with `make`, and a standing issue to pick from.
- **Setup time:** about 15 minutes. Installing Go 1.26 is most of it.
- **Free beginner issues:** 3 of 4 ([live list](https://github.com/alibaba/open-code-review/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 4 days (median over the last 30 days)
- **Paperwork:** CLA: a bot asks you to sign Alibaba's on your first PR.
- **AI-written code:** allowed if you disclose the tools and models, but no AI trailers on commits ([policy](https://github.com/alibaba/open-code-review/blob/main/CONTRIBUTING.md#ai-assisted-development))

*Checked Dec 2, 11:28 UTC.*

## `git clone` · what it is

OpenCodeReview (`ocr` on the command line) is an AI code reviewer. Point it
at a Git diff and an LLM endpoint, and it reviews every changed file and
leaves comments on exact lines, the way a colleague would on a pull request.
It mixes fixed pipelines and built-in rules (null pointers, thread safety,
SQL injection) with an agent that can read whole files and search the
codebase for context.

Alibaba used it internally for two years before open-sourcing it in May
2026, and it has passed 57,000 stars since. The project reviews its own pull
requests with it, so your first PR gets an AI review before a human looks.

## `tree` · where things live

- `internal/config/allowlist/`: which file extensions get reviewed, and
  which test paths are skipped. Most first PRs touch this.
- `internal/config/rules/rule_docs/`: one Markdown file of review rules per
  language, such as `julia.md`.
- `internal/agent/` and `internal/llm/`: the review agent and the clients
  for OpenAI, Anthropic and Bedrock. Leave these until later.
- `cmd/opencodereview/`: the CLI entry point.
- `pages/`: the website and its docs in six languages.
- `extensions/` and `plugins/`: VS Code, IDEA and coding-agent integrations.

## `make` · build it and run the tests

From the [contributing guide](https://github.com/alibaba/open-code-review/blob/main/CONTRIBUTING.md).
You need Go 1.26.10 or newer, Git and Make:

```bash
git clone https://github.com/<your-username>/open-code-review.git
cd open-code-review
git remote add upstream https://github.com/alibaba/open-code-review.git
make build
make test
```

Before you push, run `make check` (format, lint and licence headers). If you
add a new source file, `make license-add` puts the required licence header
on it; CI rejects files without one.

**Tried it:** a shallow clone took 1 second and 28 MB for 1,349 files, with
no submodules. On a recent first-time PR the project's CI ran 9 checks; the
slowest, a code-scanning job, took 2 minutes.

## `git checkout -b first-pr` · how to get your first issue

The guide points first-timers to the `good first issue` and `help wanted`
labels. Three of the four `good first issue` tickets are unassigned, but read
them before you pick one:

1. **Add a language you know.** [#470](https://github.com/alibaba/open-code-review/issues/470)
   is a standing tracking issue: "language experts wanted". Pick an
   unclaimed language from its table, open a sub-issue that references #470,
   and add the extension, the test paths to skip, and a short rules file.
   Read the latest comments first; many languages are already claimed.
2. **Check the others for overlap.** The `cache_control` bug (#700) already
   has an open PR, and someone said months ago they were working on the
   duplicate-comments bug (#709). Ask on the issue before starting either.
3. **No label needed for small fixes.** The guide suggests better error
   messages, tests for untested code, and docs. Open an issue first for
   anything bigger.

Comment on an issue only if you'll start it this week.

## `git show` · a real first PR

[#501](https://github.com/alibaba/open-code-review/pull/501) came from a
first-time contributor who claimed Julia in the #470 table. The PR registered
the `.jl` extension, skipped Julia's `test/` folder, and added a 48-line
rules file covering Julia-specific pitfalls such as type stability and
`missing` versus `NaN`. Every change came with table-test cases, 63 lines in
all. The description even explained why one common warning didn't apply to
Julia. The project's own review bot found nothing to flag, a maintainer
approved it with "LGTM", and it merged the next day.

**What to copy:** follow the shape of an earlier merged PR for the same
kind of change, and test every pattern you add.

## `git log --author` · will your PR get merged?

In the last 30 days OpenCodeReview merged 54 PRs from 32 different authors.
The median time from opening to merge was about 4 days, and the guide says
a maintainer usually reviews within a few business days. With about 230 PRs
open, small focused ones move fastest.

**Bottom line:** a focused PR that passes CI and signs the CLA is very
likely to be merged here within a week.

Rules to know before you open a PR:

- **CLA.** Sign it as soon as the bot comments; the guide says this is where
  many first-timers get stuck.
- **Conventional Commits.** Titles and commits look like
  `feat(allowlist): add Julia support`. A CI check also rejects any commit
  message containing `[skip ci]`.
- **AI help must be disclosed,** with the tools and models you used. Answers
  to reviewers must be your own words, and commits must not carry
  `Assisted-by` or similar trailers.
- **Getting help:** GitHub Discussions, linked from the guide.

## `git push` · who this repo is for

Pick OpenCodeReview if you know Go, or if you know any language well enough
to list the bugs a reviewer should catch in it. It's a good place to see how
a production AI agent is built. Skip it if you'd rather not sign a corporate
CLA.

- [ ] Run `make build` and `make test` once.
- [ ] Read issue #470 and a merged language PR, such as #501.
- [ ] Write down five bugs a reviewer should catch in your favourite language.

## `git log --oneline` · also worth a look

- **[vercel/next.js](https://github.com/vercel/next.js)**: the React
  framework, in JavaScript and TypeScript. 10 of 11 beginner issues free;
  median merge about 7 hours.
- **[swiftlang/swift-package-manager](https://github.com/swiftlang/swift-package-manager)**:
  Swift's package manager. 23 of 26 beginner issues free; median merge
  about 4 days.
- **[usebruno/bruno](https://github.com/usebruno/bruno)**: an open source
  API client, a lighter alternative to Postman. 8 of 20 beginner issues free;
  median merge about 6 days.
- **[thunderbird/thunderbird-android](https://github.com/thunderbird/thunderbird-android)**:
  Thunderbird's Android email app, in Kotlin. 42 of 47 beginner issues free;
  median merge about a day.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
