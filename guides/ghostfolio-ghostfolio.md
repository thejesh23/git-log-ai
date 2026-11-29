# Ghostfolio: your first PR to an open source wealth tracker

> Published Nov 29, 2026 as [git log --ai #005](https://gitlogai.substack.com/p/ghostfolio-your-first-pr-to-an-open). Numbers checked 2026-11-29 12:10 UTC; follow the live links for today's state.

**Today's repo: [ghostfolio/ghostfolio](https://github.com/ghostfolio/ghostfolio)**
9,800★ · picked for its open beginner issues · TypeScript (Angular and NestJS) · AGPL-3.0

## `git status` · scorecard

- **Difficulty:** Medium. Docker, a database, and one main reviewer.
- **Setup time:** about 45 minutes. PostgreSQL and Redis run in Docker, then `npm install`.
- **Free beginner issues:** 12 of 13 ([live list](https://github.com/ghostfolio/ghostfolio/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 30 hours (median over the last 30 days)
- **Paperwork:** No CLA. Add a line to `CHANGELOG.md`.
- **AI-written code:** no stated policy

*Checked Nov 29, 12:10 UTC.*

## `git clone` · what it is

Ghostfolio is a self-hosted dashboard for your investments. You record what
you buy and sell (stocks, ETFs, crypto), and it shows your net worth,
performance, dividends and allocation over time without handing your data to
a broker's app. There's a paid hosted version that funds the project, and the
open source code is the same app.

It's a modern full-stack TypeScript project: an Angular frontend, a NestJS
API, PostgreSQL through Prisma, all managed with Nx. That makes it a good
place to see how a real production app is put together.

## `tree` · where things live

- `apps/client/src/locales/`: one translation file per language
  (`messages.it.xlf` and 13 others). Most free beginner issues live here.
- `apps/client/src/app/`: the Angular frontend, page by page.
- `apps/api/src/app/`: the NestJS API. The portfolio maths is in
  `portfolio/calculator/`.
- `libs/ui/`: shared UI components, browsable in Storybook.
- `libs/common/`: types and helpers shared by client and API.
- `prisma/`: the database schema and migrations. Leave this until later.

## `make` · build it and run the tests

From the [development guide](https://github.com/ghostfolio/ghostfolio/blob/main/DEVELOPMENT.md).
You need Docker and Node.js 22.23.5 or newer.

```bash
git clone https://github.com/<your-username>/ghostfolio.git
cd ghostfolio
cp .env.dev .env
npm install
docker compose -f docker/docker-compose.dev.yml up -d
npm run database:setup
npm run start:server
```

In a second terminal, run `npm run start:client` and open
`https://localhost:4200/en`. The first user you create becomes the admin.
Tests run with:

```bash
npm test
```

For a translation you don't need any of this: you edit one XML file.

**Tried it:** a shallow clone took 2 seconds and 43 MB for 1,758 files, with
no submodules. On a recent outside PR the project's CI ran 2 checks; the
slower, building and pushing the Docker image, took 10 minutes.

## `git checkout -b first-pr` · how to get your first issue

Ghostfolio links its [newcomer issues](https://github.com/ghostfolio/ghostfolio/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee)
straight from the README. Eleven of the twelve free ones are translations,
and the maintainer has said in the threads that he doesn't assign them because
the work is ongoing. You just open a PR.

1. **Translate if you're fluent in a second language.** Each issue, like
   [Italian (#3587)](https://github.com/ghostfolio/ghostfolio/issues/3587)
   or [French (#3589)](https://github.com/ghostfolio/ghostfolio/issues/3589),
   gives the same steps: open the language's `.xlf` file, find entries with
   `state="new"`, fill in the `<target>`, set the state to `"translated"`,
   and add the changelog line the issue gives you. The Italian file alone
   has 291 untranslated entries. You don't have to do them all.
2. **Move on to code with the one free code issue**, or with a bug you hit
   while using the app. Comment on the issue first, only if you'll start it
   this week.
3. **Small docs fixes count.** One first-time contributor's PR this month
   corrected a single command in `DEVELOPMENT.md` and was merged the next morning.

## `git show` · a real first PR

[#8435](https://github.com/ghostfolio/ghostfolio/pull/8435) came from a
first-time contributor whose server ran in a time zone behind UTC, which made
portfolio dates shift back by a day. The fix was 3 lines in
`portfolio-calculator.ts`. Most of the PR was a 107-line test proving the bug
across time zones, plus a changelog entry and a description with a
before-and-after table. Review took a while: after 15 days the author left
one polite comment explaining why the fix mattered to their setup. The
maintainer approved and merged it four days later, 19 days after it opened.

**What to copy:** a small fix, a test that proves the bug, and one polite
nudge after two weeks, not daily pings.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 92 PRs. 26 of them came from 7
different authors outside the core team, many of them repeat contributors.
The median time from opening to merge was about 30 hours. Small PRs and
translations usually go in within a day or two. A bug fix that needs careful
review can take a few weeks, because one maintainer reviews almost
everything.

**Bottom line:** outside PRs do get merged, quickly if they're small; be
patient with anything that touches the portfolio maths.

Rules to know before you open a PR:

- **No CLA.** Add an entry under `## Unreleased` in `CHANGELOG.md`, as every
  merged PR does.
- **No AI policy is written down.** Disclose AI help in the PR description
  anyway, and make sure you can explain every line.
- **Getting help:** the README links a community Slack; ask there or on the
  issue.

## `git push` · who this repo is for

Pick Ghostfolio if you speak a second language and want a merged PR this
week, or if you write TypeScript and want to learn Angular and NestJS on an
app people use for their own money. Skip it if you can't run Docker on your
machine, or if waiting two weeks for a review would put you off.

- [ ] Translate ten `state="new"` strings in your language's `.xlf` file and open a PR.
- [ ] Get the dev setup running and create your admin user.
- [ ] Read `portfolio-calculator.ts` alongside one of its `.spec.ts` tests.

## `git log --oneline` · also worth a look

- **[openemr/openemr](https://github.com/openemr/openemr)**: electronic
  health records used by clinics, in PHP. 11 of 14 beginner issues free;
  AI-assisted commits need a trailer saying so.
- **[OpenTTD/OpenTTD](https://github.com/OpenTTD/OpenTTD)**: the open source
  transport-tycoon game, in C++. All 15 beginner issues free; median merge
  about 21 hours.
- **[holochain/holochain](https://github.com/holochain/holochain)**: a
  framework for peer-to-peer apps, in Rust. 8 of 9 beginner issues free;
  has a written AI policy.
- **[grafana/grafana](https://github.com/grafana/grafana)**: the dashboards
  tool, in Go and TypeScript. 42 outside PRs merged in 30 days; its AI policy
  asks you to keep at most three PRs open at once.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
