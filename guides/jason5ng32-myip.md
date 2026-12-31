# MyIP: your first PR can be two lines

> Published Dec 30, 2026 as [git log --ai #030](https://gitlogai.substack.com/p/myip-your-first-pr-can-be-two-lines). Numbers checked 2026-12-31 04:55 UTC; follow the live links for today's state.

**Today's repo: [jason5ng32/MyIP](https://github.com/jason5ng32/MyIP)**
12,674★ · editor's pick · JavaScript · AGPL-3.0

## `git status` · scorecard

- **Difficulty:** Easy. Quick setup, one language, and small starter tasks open now.
- **Setup time:** about 15 minutes. Installing Node.js 26 and the packages is most of it.
- **Free beginner issues:** 7 of 7 ([live list](https://github.com/jason5ng32/MyIP/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 13 hours for outside PRs (median over the last 30 days)
- **Paperwork:** none. No CLA and no sign-off; your code goes in under AGPL-3.0.
- **AI-written code:** no rule against it. [AGENTS.md](https://github.com/jason5ng32/MyIP/blob/dev/AGENTS.md) asks for AI tools to be credited as co-author.

*Checked Dec 31, 04:55 UTC.*

## `git clone` · what it is

MyIP is a website full of network tools. It shows your IP address and
where it appears to be, and tests whether your VPN leaks your real
address. It also checks which sites you can reach, looks up domains and
measures your speed. You can use it at [ipcheck.ing](https://ipcheck.ing)
or run your own copy with Docker.

One person maintains it, with regular help from outside. The front end is
Vue, the back end is Express, and all of it is plain JavaScript, with no
TypeScript. Several tools run on hand-kept lists, such as sites by
country or public DNS servers. Those lists are where newcomers start.

## `tree` · where things live

- `frontend/data/`: the site lists and the ad-tracker list. Start here.
- `api/data/dns-resolvers.js`: the public DNS servers, with the rules
  written at the top.
- `server/service-status-providers.js`: the services whose status pages
  MyIP watches.
- `frontend/locales/`: the text of the interface, one file per language.
- `tests/`: one test file per area. Several check the lists for you.
- `frontend/components/`: the Vue components. You need one line here
  for a status page, and little else at first.

## `make` · build it and run the tests

When you fork, untick "Copy the main branch only": work here starts from
`dev`, not `main`. The `pnpm` commands come from
[CONTRIBUTING.md](https://github.com/jason5ng32/MyIP/blob/dev/CONTRIBUTING.md):

```bash
git clone https://github.com/<your-username>/MyIP.git
cd MyIP
git checkout -b first-pr origin/dev
npm install -g pnpm
pnpm install
pnpm dev
pnpm check
```

`pnpm dev` starts the site, and `pnpm check` runs the linter, the tests
and a production build. Use pnpm only; npm and yarn create a competing
lockfile. One contributor on Windows reported a test that also fails on
an untouched `dev`, so run the check once before you change anything.

**Tried it:** a shallow clone took 2 seconds and 30 MB for 1,397 files,
with no submodules. On a recent PR, 6 checks ran; the slowest, the Docker
build, took under 3 minutes.

## `git checkout -b first-pr` · how to get your first issue

The seven beginner issues are open-ended, so nobody gets assigned and
many people can use the same one. Comment with what you'll add, check
that nobody has named it already, then open the PR. Claim something only
if you'll start it this week.

1. **[Add a status page](https://github.com/jason5ng32/MyIP/issues/513).**
   One line in each of two files. The service must be widely used, and
   its status page must return JSON at two addresses the issue gives you.
2. **[Add a country's sites](https://github.com/jason5ng32/MyIP/issues/452).**
   Only for a country you live in or whose internet you use daily.
   Argentina, Spain, Vietnam, Turkey, Italy and South Korea are wanted
   and not covered yet.
3. **[Add a DNS server](https://github.com/jason5ng32/MyIP/issues/394)**
   from your country. One object in one file.
4. **[Translate the README](https://github.com/jason5ng32/MyIP/issues/415).**
   No code. German and Korean are both wanted and still missing.

The other three ask for
[a missing site](https://github.com/jason5ng32/MyIP/issues/399),
[an ad tracker](https://github.com/jason5ng32/MyIP/issues/514) or
[a review of your country's list](https://github.com/jason5ng32/MyIP/issues/515).

## `git show` · a real first PR

[#623](https://github.com/jason5ng32/MyIP/pull/623) added a list of 16
everyday Saudi sites, from a first-time contributor who tested them on a
Saudi connection. It was 28 added lines in 7 files, plus 16 small icons.

Review bots replied within minutes. The maintainer replied after a day
and a half: three of the sites didn't load from outside the country. Did
they work inside it? The contributor re-tested all 16, found two that
could fail even locally, and swapped them. It merged about two and a half
days after opening, after one round of review.

**What to copy:** the description said how each site was tested, and which
well-known ones were left out and why.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 37 PRs, all by the maintainer. 27
came from 16 outside contributors, and 14 of those 16 had just one or two
merged. Half merged within 13 hours, and three quarters within 34.

Of the 34 outside PRs opened in that time, none is still waiting. 27
merged, and 2 more were added by hand with the author credited, though
GitHub shows them as closed. The other 5 were turned down, each with a
reason. Three were small entries with a problem at the source, such as
[a status page with 88 rows](https://github.com/jason5ng32/MyIP/pull/612).
Two were larger changes to code the maintainer preferred to keep as it is.

**Bottom line:** a small entry you've checked yourself is very likely to
merge within two days.

Rules to know before you open a PR:

- **Target `dev`,** with one change per PR.
- **Get `pnpm check` green** before you open it.
- **Translate new interface text** into all six main languages. The tests
  enforce it.
- **Ask before anything big:** open an issue first.
- **Expect a pause:** on your first PR, the checks may wait for the
  maintainer's approval.
- **Getting help:** open a blank issue, as
  [SUPPORT.md](https://github.com/jason5ng32/MyIP/blob/dev/SUPPORT.md)
  asks. There is no chat channel.

## `git push` · who this repo is for

Pick MyIP if you've never opened a PR and want to learn the whole routine
on a small change. It suits you even more if you live somewhere the lists
don't cover. Once you know the code, small bug fixes with a test merge
quickly too. Skip it if you want to write TypeScript or build a big
feature first.

- [ ] Fork with all branches, then run `pnpm check` on `dev`.
- [ ] Pick one entry and test it the way the issue describes.
- [ ] Comment on the issue with what you'll add and what you found.

## `git log --oneline` · also worth a look

- **[mirabase/mirabase](https://github.com/mirabase/mirabase)**: a memory
  and context store for AI agents, in TypeScript. 6 of 16 good first
  issues are free, and commits need a sign-off.
- **[yorukot/superfile](https://github.com/yorukot/superfile)**: a terminal
  file manager in Go. 5 good first issues are free, but the median merge
  takes about 35 days.
- **[0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)**:
  AI agent skills that make 2D game art, in Python. 13 outside authors
  merged PRs last month, with a median of about 15 hours.
- **[meshery/meshery](https://github.com/meshery/meshery)**: a manager for
  cloud native systems, in Go. More than 200 outside authors merged PRs
  last month, but code changes must go through an extra tool called
  no-mistakes.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
