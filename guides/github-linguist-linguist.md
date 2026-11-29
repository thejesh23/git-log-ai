# Linguist: your first PR to the code that labels every GitHub repo

> Published Nov 29, 2026 as [git log --ai #009](https://gitlogai.substack.com/p/linguist-your-first-pr-to-the-code). Numbers checked 2026-11-29 12:20 UTC; follow the live links for today's state.

**Today's repo: [github-linguist/linguist](https://github.com/github-linguist/linguist)**
13,810★ · picked for its open beginner issues · Ruby · MIT

## `git status` · scorecard

- **Difficulty:** Easy. Most changes are YAML and sample files.
- **Setup time:** about 10 minutes in a Codespace; longer on your own machine.
- **Free beginner issues:** 135 of 135 ([live list](https://github.com/github-linguist/linguist/issues?q=is%3Aissue+is%3Aopen+label%3A%22Good+First+Issue%22+no%3Aassignee))
- **Time to merge:** about 14 days (median over the last 30 days)
- **Paperwork:** No CLA. Show proof the language is widely used.
- **AI-written code:** no stated policy for contributors

*Checked Nov 29, 12:20 UTC.*

## `git clone` · what it is

Linguist is the library GitHub uses to decide what language each file in a
repository is written in. It produces the coloured language bar on every repo
page, picks the syntax highlighting for each file, and hides generated and
vendored files from diffs. If GitHub ever called your Perl "Raku", or showed
your config file with no colours, Linguist is where that gets fixed.

GitHub staff maintain it together with a volunteer, and anyone can propose
changes. The README says it plainly: "If your repository's language is being
reported incorrectly, send us a pull request!" Most PRs don't touch Ruby at all.

## `tree` · where things live

- `lib/linguist/languages.yml`: every language, its extensions, filenames and
  colour. Most PRs edit this file.
- `samples/`: real-world example files for each language. The classifier
  learns from these.
- `lib/linguist/heuristics.yml`: rules for telling apart languages that share
  an extension.
- `vendor/grammars/`: the syntax-highlighting grammars, one git submodule each.
- `test/`: the Ruby test suite.
- `lib/linguist/`: the Ruby code itself. Leave this until later.

## `make` · build it and run the tests

From the [contributing guide](https://github.com/github-linguist/linguist/blob/main/CONTRIBUTING.md).
The easiest way is a GitHub Codespace (the guide has a button), which comes
with Ruby, Docker and everything else installed. On your own machine:

```bash
git clone https://github.com/<your-username>/linguist.git
cd linguist/
script/bootstrap
bundle exec rake test
```

To check that the classifier still guesses every sample correctly:

```bash
bundle exec script/cross-validation --test
```

The guide says that if running tests locally is too much work, it's fine to
let CI run them on your PR.

**Tried it:** a shallow clone took 2 seconds and 53 MB for 4,993 files,
before its 568 grammar submodules (you rarely need them all). On a recent
first-time PR the project's CI ran 6 checks; the slowest, classifier
cross-validation, took 5 minutes.

## `git checkout -b first-pr` · how to get your first issue

Nobody assigns issues here. Most of the 135 `Good First Issue` tickets are
requests to add a language, like [Magma (#8353)](https://github.com/github-linguist/linguist/issues/8353)
or Algol 68. Before you start one, check the rule that decides whether it
can be merged at all:

1. **Check usage first.** A new extension needs at least 2,000 files indexed
   by GitHub search in the last year, excluding forks, spread across many
   different users (200 for one-per-repo files such as `Makefile`). Run the
   search, and if it falls short, comment that on the issue rather than
   opening a PR.
2. **Find a grammar with an allowed licence** if the language needs
   highlighting. `script/add-grammar <url>` adds and checks it.
3. **Collect real samples.** "Hello world" and tutorial code are rejected;
   use real code and state its licence.
4. **Smaller fixes:** a file GitHub labels wrongly is often fixed by a
   heuristic or one more sample. Fill in every section of the PR template,
   or it won't be reviewed.

## `git show` · a real first PR

[#8342](https://github.com/github-linguist/linguist/pull/8342) came from a
first-time contributor who taught Linguist three filenames used by OCaml's
Dune build system. A maintainer replied within ten minutes with two
requests. The checklist said samples were included, but they weren't. And
one of the filenames had only 77 search results, below the 200 required, so
it had to come out. The contributor asked which file was meant, fixed both
the next day, and ended up with 85 added lines: one YAML change and two
sample files. It was approved and merged nine days later, together with the
other PRs that went into that release.

**What to copy:** run the usage search before you open the PR, and only tick
checklist boxes that are true.

## `git log --author` · will your PR get merged?

In the last 30 days Linguist merged 39 PRs, 30 of them from 28 different
authors outside the maintainer team. Almost every PR is somebody's first.
The median time from opening to merge was about 14 days, because the
maintainers merge in batches before each release.

**Bottom line:** a PR that meets the usage rule and fills in the template is
very likely to be merged; one that doesn't will be closed.

Rules to know before you open a PR:

- **No CLA.** Contributions are released under the project's MIT licence.
- **Usage requirements are strict.** New or hobby languages are closed,
  however good the PR.
- **Merged doesn't mean live.** Changes reach github.com only after the next
  release is deployed. The maintainer's merge comment links an explanation.
- **AI:** the repo has an `AGENTS.md` for coding tools but no contributor
  policy. Samples must be real-world code with a known licence, so never
  let a tool invent them.
- **Getting help:** ask in the project's GitHub Discussions or on the issue.

## `git push` · who this repo is for

Pick Linguist if you use a language GitHub mislabels or doesn't highlight,
or if you want a first PR that's mostly research and YAML rather than Ruby.
It's ideal if you're new to open source and want to learn the full flow:
fork, template, review, merge. Skip it if you need a merge within a week.

- [ ] Open a Codespace on Linguist and run `bundle exec rake test`.
- [ ] Pick a language request and run the usage search before anything else.
- [ ] Read a merged "Add language" PR to see a complete template.

## `git log --oneline` · also worth a look

- **[dependabot/dependabot-core](https://github.com/dependabot/dependabot-core)**:
  the logic behind Dependabot's update PRs, in Ruby. All 9 beginner issues
  free; 52 outside PRs merged in 30 days.
- **[wallabag/wallabag](https://github.com/wallabag/wallabag)**: a
  self-hosted read-it-later app, in PHP. All 5 beginner issues free; median
  merge about 13 hours.
- **[OpenTTD/OpenTTD](https://github.com/OpenTTD/OpenTTD)**: the open source
  transport-tycoon game, in C++. All 15 beginner issues free. It asks for no
  LLM-generated issues or PRs.
- **[react/react-native](https://github.com/react/react-native)**: build
  mobile apps with React. 25 of 28 beginner issues free; median merge about
  a day.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
