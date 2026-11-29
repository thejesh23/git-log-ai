# Symfony: your first PR to the PHP framework, starting with translations

> Published Nov 29, 2026 as [git log --ai #008](https://gitlogai.substack.com/p/symfony-your-first-pr-to-the-php). Numbers checked 2026-11-29 12:18 UTC; follow the live links for today's state.

**Today's repo: [symfony/symfony](https://github.com/symfony/symfony)**
31,482★ · picked for its open beginner issues · PHP · MIT

## `git status` · scorecard

- **Difficulty:** Easy for translations; Medium for code.
- **Setup time:** about 10 minutes for a translation, half an hour for code. `composer update` takes the time.
- **Free beginner issues:** 17 of 17 ([live list](https://github.com/symfony/symfony/issues?q=is%3Aissue+is%3Aopen+label%3A%22Good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 5 hours (median over the last 30 days)
- **Paperwork:** No CLA. Pick the right target branch.
- **AI-written code:** no stated policy

*Checked Nov 29, 12:18 UTC.*

## `git clone` · what it is

Symfony is a PHP web framework and a set of about 50 standalone components:
HTTP handling, routing, forms, validation, mail, the console, and more.
Even if you've never built a Symfony app, you've probably used its code:
Laravel, Drupal and many other PHP projects are built on its components.

It's backed by a company (SensioLabs) and a large core team, with thousands
of contributors over two decades. The code is organised one folder per
component, so a fix in the Mailer or the Finder rarely touches anything
else.

## `tree` · where things live

- `src/Symfony/Component/`: one folder per component (`Mailer`, `Finder`,
  `Validator`, `Form`, …), each with its own `Tests/` folder.
- `src/Symfony/Component/Validator/Resources/translations/`: the error
  messages users see, one `.xlf` file per language. This is where the free
  beginner issues live.
- `src/Symfony/Component/Form/Resources/translations/` and
  `src/Symfony/Component/Security/Core/Resources/translations/`: more
  translation files.
- `src/Symfony/Bridge/`: integrations with Twig, Doctrine and others.
- `src/Symfony/Bundle/FrameworkBundle/`: the glue that turns components into
  a full framework. Leave this until later.

## `make` · build it and run the tests

From the [quick reference in Symfony's contributing docs](https://symfony.com/doc/current/contributing/code/bugs.html).
Bug fixes go to the oldest maintained branch (6.4 today):

```bash
git clone https://github.com/<your-username>/symfony.git
cd symfony
git remote add upstream https://github.com/symfony/symfony.git
git fetch upstream
git checkout -b fix_XXX upstream/6.4
composer update
php ./phpunit src/Symfony/Component/Finder
```

For a translation you only edit an XML file, so you can skip `composer
update` and let CI run the checks.

**Tried it:** a shallow clone took 7 seconds and 170 MB for 17,055 files,
with no submodules. On a recent first-time PR the project's CI ran 15
checks; the slowest, a test job on the lowest supported PHP version, took
11 minutes.

## `git checkout -b first-pr` · how to get your first issue

Every free `Good first issue` today is a "Missing translations" issue, one
per language: Romanian, Norwegian, Finnish, Urdu, Galician and more. Each
issue lists the exact files and four rules:

1. **You must be a native speaker** of that language.
2. **Match the tone** of the existing translations in that file.
3. **Target branch 6.4** in your PR.
4. **Keep the indentation** exactly as it is.

The issue links a short example of a finished PR. Start with
[Romanian (#66105)](https://github.com/symfony/symfony/issues/66105) or
[Norwegian Bokmål (#64507)](https://github.com/symfony/symfony/issues/64507)
if you speak them. Check the comments first: if someone has opened a PR,
review theirs instead. Comment only if you'll start it this week.

For code, there's no label to wait for. Find a bug in a component you use,
check whether an issue exists, and send a fix with a test. A PR doesn't
need an issue if you explain the bug in the description.

## `git show` · a real first PR

[#68454](https://github.com/symfony/symfony/pull/68454) was a first-time
contributor's fix in the Mailgun mail bridge: inline images in emails stopped
showing after an earlier change in how Symfony references them. The
description named that earlier PR and explained, step by step, why Mailgun
broke. The fix added 35 lines in two files, half of them a test. A bot
welcomed them as a first-time contributor. The next day a core maintainer
merged it, after pushing one small change to the test so it also passes with
an older dependency version that the bridge still supports. Total time: 19
hours.

**What to copy:** target the right branch, name the change that caused the
bug, and include the test.

## `git log --author` · will your PR get merged?

In the last 30 days Symfony merged 80 PRs, 43 of them from 22 different
authors outside the core team. The median time from opening to merge was
about 5 hours, the fastest of any repo we've covered so far. Translation
PRs from native speakers are often merged the same day.

**Bottom line:** small fixes and translations get merged fast here, as long
as they target the right branch.

Rules to know before you open a PR:

- **No CLA.** Fill in the PR template's table: branch, bug fix or feature,
  deprecations, issue. Prefix the title with the component, as in
  `[Finder] Don't traverse ignored directories`.
- **Branches matter.** Bug fixes target the lowest maintained branch where
  the bug exists; new features target the development branch and need a
  `CHANGELOG.md` entry.
- **No AI policy is written down.** Disclose AI help anyway, and make sure
  you can explain every line. The core team reviews quickly and closely.
- **Getting help:** the `#contribs` channel on the Symfony Slack, linked
  from the contributing docs.

## `git push` · who this repo is for

Pick Symfony if you're a native speaker of one of the listed languages:
it's one of the fastest ways to get a merged PR into a project this big. PHP
developers who use Symfony or Laravel should look for a bug in a component
they know. Skip it if you'd rather not deal with branch rules; picking the
wrong base branch is the most common first-PR mistake here.

- [ ] Open your language's "Missing translations" issue and read the example PR.
- [ ] Fork, branch from `upstream/6.4`, and edit only the listed `.xlf` files.
- [ ] Ask a second native speaker to read your strings before you open the PR.

## `git log --oneline` · also worth a look

- **[openemr/openemr](https://github.com/openemr/openemr)**: electronic
  health records used by clinics, in PHP. 11 of 14 beginner issues free;
  AI-assisted commits need a trailer saying so.
- **[grafana/grafana](https://github.com/grafana/grafana)**: the dashboards
  tool, in Go and TypeScript. 42 outside PRs merged in 30 days; its AI policy
  asks you to keep at most three PRs open at once.
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)**: run large
  language models locally, in C/C++. 33 of 35 beginner issues free; median
  merge about 22 hours.
- **[mobile-dev-inc/Maestro](https://github.com/mobile-dev-inc/Maestro)**:
  end-to-end testing for mobile and web apps, in Kotlin. 8 of 9 beginner
  issues free; median merge about 4 hours.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
