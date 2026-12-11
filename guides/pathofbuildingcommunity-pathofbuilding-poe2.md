# Path of Building: your first PR to the Path of Exile 2 build planner

> Published Dec 11, 2026 as [git log --ai #021](https://gitlogai.substack.com/p/path-of-building-your-first-pr-to). Numbers checked 2026-12-11 13:42 UTC; follow the live links for today's state.

**Today's repo: [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2)**
2,040★ · editor's pick · Lua · MIT

## `git status` · scorecard

- **Difficulty:** Medium. Setup is quick and fixes are small, but there's only one beginner issue, and reviews come in bursts.
- **Setup time:** about 15 minutes. Clone and run the bundled Windows program (Wine on Linux); tests run in Docker.
- **Free beginner issues:** 1 of 1 ([live list](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 18 hours for outside PRs merged in the last 30 days, but see the caution below
- **Paperwork:** none. No CLA and no sign-off.
- **AI-written code:** no stated policy

*Checked Dec 11, 13:42 UTC.*

## `git clone` · what it is

Path of Building is the build planner many Path of Exile players keep open
next to the game. You plan a character's passive tree, gear and skills,
and it calculates damage, defences and how much each choice changes them.
This repository is the community version for Path of Exile 2.

It's a desktop program written in Lua, running on a small bundled engine.
Most of the code is game maths: parsing item text such as "+30% increased
Fire Damage" into modifiers, then combining them the way the game does.

## `tree` · where things live

- `src/Modules/`: the calculations. `CalcOffence.lua` and
  `CalcDefence.lua` are the big ones, and `ModParser.lua` turns item and
  passive text into modifiers.
- `src/Classes/`: the user interface and objects such as `Item.lua` and
  the tabs.
- `src/Data/`: game data. Many files here are generated; their header says
  "do not edit", so change the scripts in `src/Export/` instead.
- `spec/System/`: the tests, written with busted, for example
  `TestSkills_spec.lua`.
- `docs/rundown.md`: a tour of the code base, worth reading first.

## `make` · build it and run the tests

From [CONTRIBUTING.md](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/blob/dev/CONTRIBUTING.md).
There's nothing to compile. The main branch for pull requests is `dev`:

```bash
git clone -b dev https://github.com/<your-username>/PathOfBuilding-PoE2.git
cd PathOfBuilding-PoE2
git checkout -b first-pr
docker compose up
```

`docker compose up` runs the whole test suite in the project's test
image. To use the program itself, start
`runtime/Path of Building-PoE2.exe` on Windows, or the same file with
Wine on Linux. Run from the repository, it opens in Dev Mode: `F5`
restarts it with your changes, and holding `Alt` shows extra debugging
detail in tooltips.

If you change how item or passive text is parsed, rebuild the mod cache
(hold `Ctrl` while starting the program) and commit the regenerated
`src/Data/ModCache.lua`; CI checks it.

**Tried it:** a shallow clone took 17 seconds and 829 MB for about 2,000
files, with no submodules. On a recent outside PR, CI ran 6 checks,
including the tests split into three parts; the slowest took about 2.5
minutes.

## `git checkout -b first-pr` · how to get your first issue

There's a single `good first issue`,
[#582](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/issues/582),
about how effective health treats evasion. The real supply is the bug
tracker: 24 open issues are labelled `bug`, and 42 have no label yet.

1. **Start from something you play.** If your build shows a number you
   know is wrong in game, check its breakdown in the Calcs tab, then
   search the issues for it.
2. **Report it the way the template asks:** steps to reproduce and a
   build share code, which the maintainers say lets them reproduce bugs
   much faster.
3. **Unsupported modifiers are fair game.** The contributing guide says
   even "a minor modifier on a rarely-used unique" is a fine request.
   Holding `Alt` on the passive tree highlights modifiers the planner
   doesn't understand yet.

## `git show` · a real first PR

[#2694](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/pull/2694)
was its author's first PR here. While a reviewer discussed another PR,
they spotted a side effect: the code for the "Inspiring Ally" support
made a shallow copy of a skill's settings, then marked the copy as a
companion skill. Because the copy shared a table with the original, the
player's own skill was marked too, and bonuses meant for "while your
Companion is in your Presence" switched on without a companion. The fix
added 3 lines to `CalcOffence.lua` to give the copy its own table, plus an
18-line test with a real skill setup. The description explained the
cause step by step and how it was checked. The maintainer approved it,
and it merged 7 hours after it opened.

**What to copy:** explain the chain from cause to the number players see,
and add a test that builds the exact case.

## `git log --author` · will your PR get merged?

In the last 30 days the project merged 72 PRs. One maintainer merged all
of them; 70 came from 23 outside contributors, with a median of about 18
hours from opening to merge.

Here's the caution: merges come in bursts, around game updates. The
project merged 66 PRs in August, one each in October and November, and
72 in the first 11 days of December, when two new releases shipped. In
quiet months a PR can wait weeks; one merged this week had been open for
two months. 117 PRs are open now.

Of the 122 PRs opened in the last 30 days, 66 have merged, 7 were closed,
and 49 are still open.

**Bottom line:** a small, tested fix sent now, while the maintainer is
merging, has a good chance of landing within days. If you hit a quiet
month, expect to wait.

Rules to know before you open a PR:

- **Open it against `dev`,** not `master`.
- **Test it thoroughly,** and add a busted test in `spec/System/` for
  calculation fixes.
- **Never edit generated files by hand.** Change the export scripts and
  commit both.
- **Commit the regenerated `ModCache.lua`** when parsing changes.
- **Getting help:** the contributors' Discord, by invitation; the
  contributing guide says to message a maintainer for one.

## `git push` · who this repo is for

Pick Path of Building if you play Path of Exile 2 and want your fix used
by other players. Lua is small and quick to learn, and each fix is
usually a few lines plus a test. Skip it if you've never played: knowing
the game is most of the work.

- [ ] Run the tests with `docker compose up`.
- [ ] Read `docs/rundown.md` and one test in `spec/System/`.
- [ ] Open your own build in Dev Mode and look for one wrong or
  unsupported modifier.

## `git log --oneline` · also worth a look

- **[vortex-data/vortex](https://github.com/vortex-data/vortex)**: a
  columnar file format and compression framework, in Rust, now a Linux
  Foundation project. 6 of 6 beginner issues free, though they aren't
  small; median merge about 11 hours.
- **[weave-os/router](https://github.com/weave-os/router)**: routes each
  prompt to the right AI model, in Go. No beginner issues, but 21 outside
  authors merged PRs last month; median merge about 10 hours.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
