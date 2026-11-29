# Uptime Kuma: your first PR to a 95k-star self-hosted monitor

> Published Nov 29, 2026 as [git log --ai #004](https://gitlogai.substack.com/p/uptime-kuma-your-first-pr-to-a-95k). Numbers checked 2026-11-29 12:07 UTC; follow the live links for today's state.

**Today's repo: [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma)**
95,021★ · picked for its open beginner issues · JavaScript and Vue · MIT

## `git status` · scorecard

- **Difficulty:** Easy. One language, one `npm ci`, free issues today.
- **Setup time:** about 15 minutes. Installing Node packages takes the time.
- **Free beginner issues:** 8 of 10 ([live list](https://github.com/louislam/uptime-kuma/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 2 days (median over the last 30 days)
- **Paperwork:** No CLA
- **AI-written code:** allowed only as an assistant; unreviewed AI PRs get you banned ([policy](https://github.com/louislam/uptime-kuma/blob/master/AGENTS.md))

*Checked Nov 29, 12:07 UTC.*

## `git clone` · what it is

Uptime Kuma is a self-hosted tool that watches your websites and services and
tells you when one goes down. You run it in Docker on a spare server, add
"monitors" (HTTP, ping, DNS, databases and many more), and it sends alerts to
Slack, Telegram, email, or about a hundred other services. It also makes
public status pages.

It started as one developer's project and is now run by a small team of
volunteer maintainers. The frontend is Vue 3 and the backend is Node.js, both
in one repo with one `package.json`, which makes it one of the easiest
large projects to get running.

## `tree` · where things live

- `server/notification-providers/`: one file per alert service. A very
  common first contribution.
- `src/components/notifications/`: the settings form for each of those
  services.
- `src/lang/en.json`: every piece of UI text. New text goes here first.
- `server/monitor-types/`: one file per kind of check (HTTP, DNS, …).
- `src/pages/`: the main screens, such as `EditMonitor.vue` and `Settings.vue`.
- `test/`: backend tests and Playwright end-to-end tests.
- `db/`: the database and its migrations. Leave this until later.

## `make` · build it and run the tests

From the [contributing guide](https://github.com/louislam/uptime-kuma/blob/master/CONTRIBUTING.md).
You need Node.js 20.4 or newer and npm 9.3 or newer.

```bash
git clone https://github.com/<your-username>/uptime-kuma.git
cd uptime-kuma
npm ci
npm run dev
```

`npm run dev` starts the frontend on port 3000 and the backend next to it.
To run the tests:

```bash
npm run build
npm test
```

Run `npm run lint` before you push; CI checks it too.

**Tried it:** a shallow clone took 2 seconds and 14 MB for 957 files, with
no submodules. On a recent outside PR the project's CI ran 18 checks; the
slowest, the ARM test job, took 4 minutes. Fast feedback.

## `git checkout -b first-pr` · how to get your first issue

Uptime Kuma doesn't assign issues. The guide asks you to leave a short
comment saying you're working on one, so others don't duplicate it. Read the
existing comments first: on older issues someone may already have tried.

1. **Start from the live list:** [open `good first issue`, no assignee](https://github.com/louislam/uptime-kuma/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee).
   [#7044](https://github.com/louislam/uptime-kuma/issues/7044) (link a
   maintenance window's start and end times in the form) and
   [#3778](https://github.com/louislam/uptime-kuma/issues/3778) (webhook
   messages break with multiline text) were both active this week. Comment
   only if you'll start it this week.
2. **Small bug fixes are welcome without asking first.** Keep the PR to one
   fix and test it yourself; junior maintainers can merge these.
3. **Big changes need a conversation first:** open an issue or an empty
   draft PR before writing a new feature.
4. **No code required:** translations happen on Weblate, not in PRs. A PR
   that adds a missing text key to `src/lang/en.json` is still welcome.

## `git show` · a real first PR

[#8213](https://github.com/louislam/uptime-kuma/pull/8213) was a first-time
contributor's fix for [#8181](https://github.com/louislam/uptime-kuma/issues/8181).
The change was one line in `src/pages/Settings.vue`: a fallback of 180 days
became 365. The work was in the description. It explained that the server
already used 365, pointed to the earlier PR that changed it, and said why
they chose to match the server rather than change it back. A maintainer
approved it the next day with a one-word review, and it merged two days after
it was opened.

**What to copy:** a tiny diff with a description that explains *why*,
including the alternative you didn't choose.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 62 PRs, 13 of them from 9 different
authors outside the maintainer team (the rest include translation updates).
The median time from opening to merge was about 2 days.

**Bottom line:** small, tested fixes merge within days here; new
notification providers merge too, if you include the screenshots they ask for.

Rules to know before you open a PR:

- **No CLA.** Fill in the PR template and checklist, keep it in draft until
  it's fully tested, then request review.
- **AI: read [AGENTS.md](https://github.com/louislam/uptime-kuma/blob/master/AGENTS.md)
  before you start.** "This project does not accept vibe coding / AI slop."
  You may use AI to understand the code, but you must understand, review and
  test every change, and never use AI to answer review comments. The penalty
  is a public warning PR and a ban.
- **New notification providers** need screenshots of UP, DOWN, certificate
  expiry, domain expiry, and the test button in the PR description.
- **Getting help:** comment on the issue describing where you're stuck; the
  guide says maintainers are happy to help.

## `git push` · who this repo is for

Pick Uptime Kuma if you know JavaScript, or want to learn Vue on a real app
that people run in production. You can be up and running in an evening and
see your change in the browser straight away. Skip it if you were hoping to
let an AI tool write the PR for you; here that ends badly.

- [ ] Run `npm ci` and `npm run dev`, and add one monitor in your local copy.
- [ ] Read one notification provider file and its Vue form side by side.
- [ ] Pick one issue from the live list and comment that you're on it.

## `git log --oneline` · also worth a look

- **[NixOS/nix](https://github.com/NixOS/nix)**: the Nix package manager, in
  C++. 26 of 28 beginner issues are free; median merge about 12 hours. Read
  its automation/AI policy first.
- **[dependabot/dependabot-core](https://github.com/dependabot/dependabot-core)**:
  the logic behind Dependabot's update PRs, in Ruby. All 9 beginner issues
  are free; 52 outside PRs merged in 30 days.
- **[react/react-native](https://github.com/react/react-native)**: build
  mobile apps with React. 25 of 28 beginner issues are free; median merge
  about a day.
- **[mobile-dev-inc/Maestro](https://github.com/mobile-dev-inc/Maestro)**:
  end-to-end testing for mobile and web apps, in Kotlin. 8 of 9 beginner
  issues free; median merge about 4 hours.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
