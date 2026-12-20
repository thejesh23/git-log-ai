# MudBlazor: your first PR to the Blazor component library

> Published Dec 20, 2026 as [git log --ai #025](https://gitlogai.substack.com/p/mudblazor-your-first-pr-to-the-blazor). Numbers checked 2026-12-20 19:52 UTC; follow the live links for today's state.

**Today's repo: [MudBlazor/MudBlazor](https://github.com/MudBlazor/MudBlazor)**
10,688★ · editor's pick · C# · MIT

## `git status` · scorecard

- **Difficulty:** Easy. Setup is short, beginner issues are free, and reviews come within days. Many of those issues are old, so check yours still happens.
- **Setup time:** about 20 minutes. The .NET 11 SDK; the first test build is most of it.
- **Free beginner issues:** 25 of 29 ([live list](https://github.com/MudBlazor/MudBlazor/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about a day and a half for outside PRs (median over the last 30 days)
- **Paperwork:** none. No CLA and no sign-off.
- **AI-written code:** welcome, but say how you used it, and record any before and after video yourself, by hand ([CONTRIBUTING.md](https://github.com/MudBlazor/MudBlazor/blob/dev/CONTRIBUTING.md))

*Checked Dec 20, 19:52 UTC.*

## `git clone` · what it is

MudBlazor is a library of Material Design components for Blazor,
Microsoft's framework for building web apps in C# instead of JavaScript.
Buttons, forms, date pickers, dialogs, tabs and a large data grid: you
drop them into a Razor page and write the logic in C#.

Each component is a `.razor` file with a C# class behind it and a SCSS
file for its styles. The documentation site at mudblazor.com is part of
the same repo, and so are the tests for every component.

## `tree` · where things live

- `src/MudBlazor/Components/`: one folder per component, with its
  `.razor` and `.razor.cs` files.
- `src/MudBlazor/Styles/components/`: one SCSS file per component.
- `src/MudBlazor.UnitTests/`: bUnit tests, one file per component, such
  as `TabsTests.cs`.
- `src/MudBlazor.UnitTests.Viewer/`: small test pages you can open and
  click through.
- `src/MudBlazor.Docs/`: the documentation site and its examples.
- `AGENTS.md`: build and test rules written for AI agents, and a good
  map of the repo for anyone.

## `make` · build it and run the tests

From [CONTRIBUTING.md](https://github.com/MudBlazor/MudBlazor/blob/dev/CONTRIBUTING.md)
and `AGENTS.md`. Branch from `dev`, not `main`:

```bash
git clone https://github.com/<your-username>/MudBlazor.git
cd MudBlazor
git checkout dev
git checkout -b fix/my-first-fix
dotnet --version
dotnet test src/MudBlazor.UnitTests/MudBlazor.UnitTests.csproj -p:SkipBunCompile=true
dotnet tools/watch.cs
```

`global.json` pins the SDK to the 11.0.100 band; any newer patch of it
works. Run the tests for the component you changed, not the whole
solution. `dotnet tools/watch.cs` runs the docs site locally and rebuilds
when you edit, which is how you check your change by eye. CI runs
`dotnet format` on the files you changed, so run it too.

**Tried it:** a shallow clone took 2 seconds and 43 MB for 3,711 files,
with no submodules. On a recent PR, CI ran 13 checks; the slowest, the
docs tests, took about 5 minutes.

## `git checkout -b first-pr` · how to get your first issue

MudBlazor has 25 unassigned `good first issue` items, but all of them are more
than a year old. Before you start:

1. **Reproduce it on `dev`.** Run the docs site and try the issue's
   example. Some old issues are already fixed, and some were tried and
   undone: a December fix for one of them was reverted before release.
2. **Say you're working on it.** Comment on the issue so nobody else
   starts the same fix, and search open PRs first. The PR template warns
   that duplicates are closed as invalid.
3. **Or report your own.** Today's example started with a bug its author
   hit and reported, with a video, twelve minutes before opening the fix.

Styling fixes are the gentlest start: CONTRIBUTING says CSS-only changes
need no unit tests.

## `git show` · a real first PR

[#14373](https://github.com/MudBlazor/MudBlazor/pull/14373) was its
author's first merged PR here. In right-to-left layouts, used for
languages such as Arabic and Hebrew, the switch component didn't mirror:
its thumb still started on the left. The author reported it in
[#14372](https://github.com/MudBlazor/MudBlazor/issues/14372) with a
screen recording.

The fix was 10 added lines in one SCSS file, copying the right-to-left
pattern the slider component already used. The description named that
pattern, said what didn't change, and said why there was no unit test.

The project's AI review bot approved it, and the maintainer merged it
about 6 hours after it opened, adding that mirroring the arrow keys could
be a good follow-up. The same author sent that follow-up the next day; it
merged in about an hour.

**What to copy:** reuse a pattern the codebase already has, and say so in
the description.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 280 PRs; one maintainer merged 269
of them and wrote most of the rest. 60 came from 23 outside contributors,
with a median of about a day and a half from opening to merge. A quarter
merged within 10 hours; a quarter took more than four and a half days.
One prolific contributor sent 18 of those 60, mostly docs. 20 of the 23
had just one or two PRs merged.

Of the 97 outside PRs opened in the last 30 days, 47 have merged, 27 were
closed, and 23 are still open. The pace is steady: more than 100 merges
in every month since July, and 242 so far in December.

**Bottom line:** a small, focused fix with a hand-recorded before and
after is very likely to merge within a few days.

Rules to know before you open a PR:

- **Target `dev`,** and keep one topic per PR.
- **Title it `MudComponent: What changes for users`,** for example
  `MudSwitch: Mirror thumb in RTL`.
- **Record the before and after yourself** if anything visible changes.
  Recordings made by an AI tool or script aren't accepted.
- **Add tests** when you change logic. CSS-only changes need none.
- **Merge `dev` into your branch to update it. Don't rebase.**
- **Getting help:** ask on the issue, or in the PR. The checklist says
  "If you're unsure about any of these, please ask!"

## `git push` · who this repo is for

Pick MudBlazor if you write C#, know a little CSS, and want to see your
fix ship in a widely used Blazor library. Skip it if you've never
run a web app locally and don't want to learn .NET's tooling.

- [ ] Install the .NET 11 SDK and run the unit tests.
- [ ] Run `dotnet tools/watch.cs` and open a component's docs page.
- [ ] Pick a `good first issue` and reproduce it on `dev`.

## `git log --oneline` · also worth a look

- **[immich-app/immich](https://github.com/immich-app/immich)**: a
  self-hosted photo and video library. 4 free `good first issue` items;
  29 outside authors merged PRs last month, median merge about a week.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
