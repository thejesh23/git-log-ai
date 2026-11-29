# Jellyfin: your first C# PR to the free media server

> Published Nov 29, 2026 as [git log --ai #010](https://gitlogai.substack.com/p/jellyfin-your-first-c-pr-to-the-free). Numbers checked 2026-11-29 12:22 UTC; follow the live links for today's state.

**Today's repo: [jellyfin/jellyfin](https://github.com/jellyfin/jellyfin)**
59,880★ · picked for how many outside PRs it merges · C# · GPL-2.0

## `git status` · scorecard

- **Difficulty:** Medium. Few labelled issues, and reviews can take weeks.
- **Setup time:** about 30 minutes. The .NET 10 SDK, plus a copy of the web client.
- **Free beginner issues:** 4 of 4 ([live list](https://github.com/jellyfin/jellyfin/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 6 weeks (median over the last 30 days)
- **Paperwork:** No CLA. Fill in the PR template's "Code assistance" section.
- **AI-written code:** allowed if reviewed and tested; never for PR text or comments ([policy](https://jellyfin.org/docs/general/contributing/llm-policies))

*Checked Nov 29, 12:22 UTC.*

## `git clone` · what it is

Jellyfin is a free media server: you point it at your folders of films,
shows, music and photos, and it streams them to your TV, phone or browser,
transcoding on the fly when a device needs it. It started in 2018 as a
community fork of Emby, after Emby went closed source, and it has no paid
tier: "no strings attached", as its README puts it.

This repo is the server and its API, written in C# on .NET. The web
interface and the apps live in separate repos under the same organisation,
so you can work on the backend without touching any frontend code.

## `tree` · where things live

- `Jellyfin.Api/`: the HTTP API controllers and request parsing.
- `MediaBrowser.Providers/`: metadata fetchers for posters, ratings and
  descriptions.
- `MediaBrowser.MediaEncoding/`: everything that drives ffmpeg (transcoding,
  subtitles, attachments).
- `Emby.Server.Implementations/`: the core services, including plugins and
  the library scanner.
- `tests/`: one test project per main project, such as `Jellyfin.Api.Tests`.
- `Emby.Naming/`: how file names become episodes and movies. Small,
  well-tested, good for a first look.

## `make` · build it and run the tests

From the [README](https://github.com/jellyfin/jellyfin/blob/master/README.md).
Install the .NET 10 SDK. To run the server you also need the web client's
files: download a release of `jellyfin-web` or build it from its repo.

```bash
git clone https://github.com/<your-username>/jellyfin.git
cd jellyfin
dotnet run --project Jellyfin.Server --webdir /absolute/path/to/jellyfin-web/dist
```

Run the tests with:

```bash
dotnet test
```

Visual Studio and VS Code work too: open the solution and press F5.

**Tried it:** a shallow clone took 1 second and 26 MB for 2,701 files, with
no submodules. On a recent first-time PR the project's CI ran 18 checks;
the slowest took 10 minutes.

## `git checkout -b first-pr` · how to get your first issue

Jellyfin's [development guide](https://jellyfin.org/docs/general/contributing/development)
says to browse the issue list, pick one, and start. Issues aren't assigned.
If there's no issue for your change, open one first and reference it in
the PR.

The honest state of the [beginner list](https://github.com/jellyfin/jellyfin/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee):
4 issues, all free, all old, with 5 to 14 comments each. Several people have
said they'd work on some of them. Read the whole thread before you start. So:

1. **Fix something you've hit yourself.** Most merged outside PRs fix a real
   bug the author ran into, often in media handling or plugins.
2. **Search for a bug report with a clear reproduction**, then comment that
   you're working on it, only if you'll start it this week.
3. **New features that touch several Jellyfin projects** go to the
   [jellyfin-meta discussions](https://github.com/jellyfin/jellyfin-meta/discussions)
   first.
4. **No code required:** translations happen on Jellyfin's Weblate, and the
   documentation site takes PRs too.

## `git show` · a real first PR

[#18573](https://github.com/jellyfin/jellyfin/pull/18573) fixed a
months-old bug: some files wouldn't play because extracting their
attachments failed. The first-time contributor's fix deleted a whole code
path, 127 lines out and 4 in. The description explained why the old path was
no longer needed, and said no code assistance was used. A maintainer pushed
back, worried the old path was faster. The contributor didn't argue in the
abstract. They timed both versions on a file with 11 attachments: about 150
milliseconds each. Two approvals followed that day, and it merged 11 days
after opening.

**What to copy:** when a reviewer raises a concern, answer with a
measurement, not an opinion.

## `git log --author` · will your PR get merged?

In the last 30 days Jellyfin merged 32 PRs, 23 of them from 16 different
authors outside the core team. The median time from opening to merge was
about 6 weeks, because a small volunteer team reviews everything carefully.
Small, clear fixes often go faster: the PR above took 11 days.

**Bottom line:** outside PRs get merged regularly here, but plan for weeks,
and keep each PR to one focused change.

Rules to know before you open a PR:

- **No CLA.** Use the PR template: what changed, how code assistance was
  used, and `Fixes #` for the issue. Titles should be short and imperative
  ("Fix X", not "Fixed X").
- **AI policy is detailed.** Read the [LLM policy](https://jellyfin.org/docs/general/contributing/llm-policies)
  before you start. AI-written PR descriptions, issues or comments are
  prohibited; code must be focused, cleaned up, tested, and explained in your
  own words. Pure vibe coding is rejected.
- **Getting help:** the project's Matrix chat, linked from the README.

## `git push` · who this repo is for

Pick Jellyfin if you know C# or .NET and run it at home, so you already know
where it hurts. It's a good place to learn a large, real-world .NET codebase
with careful reviewers. Skip it if you want a merged PR this month or a
labelled issue to start from.

- [ ] Build the server and run `dotnet test` once.
- [ ] Read `Emby.Naming/` and its tests to see how the code is structured.
- [ ] Write down one bug you've hit in Jellyfin and search the issues for it.

## `git log --oneline` · also worth a look

- **[keploy/keploy](https://github.com/keploy/keploy)**: API test generation
  and sandboxes, in Go. 47 of 54 beginner issues free, but outside PRs took a
  median of about two months to merge.
- **[apache/seatunnel](https://github.com/apache/seatunnel)**: data
  integration at scale, in Java. 53 of 71 beginner issues free; reviews are
  slow too.
- **[NixOS/nix](https://github.com/NixOS/nix)**: the Nix package manager, in
  C++. 26 of 28 beginner issues free; median merge about 12 hours.
- **[mobile-dev-inc/Maestro](https://github.com/mobile-dev-inc/Maestro)**:
  end-to-end testing for mobile and web apps, in Kotlin. 8 of 9 beginner
  issues free; median merge about 4 hours.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
