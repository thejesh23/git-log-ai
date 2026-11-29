# Jenkins: your first Java PR to the automation server

> Published Nov 29, 2026 as [git log --ai #011](https://gitlogai.substack.com/p/jenkins-your-first-java-pr-to-the). Numbers checked 2026-11-29 12:25 UTC; follow the live links for today's state.

**Today's repo: [jenkinsci/jenkins](https://github.com/jenkinsci/jenkins)**
26,827★ · picked for its open beginner issues · Java · MIT

## `git status` · scorecard

- **Difficulty:** Medium. A Maven build, and the issues are old ones.
- **Setup time:** about an hour. Installing a JDK and Maven's first download take the time.
- **Free beginner issues:** 11 of 11 ([live list](https://github.com/jenkinsci/jenkins/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 2 days (median over the last 30 days)
- **Paperwork:** No CLA. Keep every section of the PR template.
- **AI-written code:** no stated policy

*Checked Nov 29, 12:25 UTC.*

## `git clone` · what it is

Jenkins is the automation server that has run builds, tests and
deployments for companies of every size since 2011. You define jobs or
pipelines, and Jenkins runs them on its own machines or on agents. Plugins
connect it to almost any tool. It's one of the most widely used CI/CD tools
in the world, and many developers meet it at their first job.

This repo is Jenkins core: the server, its web UI, and the plugin system.
The plugins live in their own repos. The project is run by an open
community with its own governance, and it has a long habit of welcoming new
contributors, down to a bot that congratulates you when your first PR merges.

## `tree` · where things live

- `core/src/main/java/hudson/`: the core model (jobs, builds, nodes). The
  name is from Jenkins's old name, Hudson.
- `core/src/main/resources/`: the web pages, written as Jelly templates with
  `.properties` files for their text.
- `test/src/test/java/`: the functional tests that start a real Jenkins.
- `src/main/scss/`: the UI's styles. Small CSS fixes are a common first PR.
- `war/`: packages everything into `jenkins.war` and holds the frontend
  JavaScript.
- `cli/` and `websocket/`: smaller modules. Leave them until later.

## `make` · build it and run the tests

From the [contributing guide](https://github.com/jenkinsci/jenkins/blob/master/CONTRIBUTING.md).
You need JDK 21 or 25 and Maven 3.9.6 or newer. The fastest build skips
tests:

```bash
git clone https://github.com/<your-username>/jenkins.git
cd jenkins
mvn -am -pl war,bom -Pquick-build clean install
mvn -pl war hpi:run
```

The second command starts a development Jenkins at
`http://localhost:8080/jenkins/`. Edits to Jelly pages show up on reload.
For tests, the guide offers three profiles: `light-test` (unit tests only),
`smoke-test`, and `all-tests`. The full suite is slow, so it's fine to let
CI run it.

**Tried it:** a shallow clone took 3 seconds and 75 MB for 12,592 files,
with no submodules. On a recent first-time PR the project's CI ran 15
checks; the slowest, the project's own Jenkins build, took about three and a
half hours.

## `git checkout -b first-pr` · how to get your first issue

The guide points newcomers to the [`good first issue` list](https://github.com/jenkinsci/jenkins/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee).
All 11 are unassigned today. Most were imported from Jenkins's old Jira
tracker (they start with `[JENKINS-…]`), so some are years old. Read the
comments to see whether anyone has tried before.

1. **Small, self-contained ones:** [#17339](https://github.com/jenkinsci/jenkins/issues/17339)
   asks to fix one kind of SpotBugs warning (relying on the platform's
   default text encoding) across core.
   [#14784](https://github.com/jenkinsci/jenkins/issues/14784) asks to limit
   the size of the RSS changelog. Comment only if you'll start it this week.
2. **Old issues outside the label work too.** Today's example PR fixed an
   issue from 2023 that had no beginner label.
3. **Minor improvements don't need an issue.** The PR template says so;
   major features do.
4. **No code required:** the Jenkins [Participate page](https://www.jenkins.io/participate/)
   lists documentation, translation and testing work.

## `git show` · a real first PR

[#27821](https://github.com/jenkinsci/jenkins/pull/27821) fixed an issue
imported from Jira in 2023: a build's "Recorded Fingerprints" page showed
only "Jenkins" in the browser tab instead of a real title. The first-time
contributor changed one Jelly template and added a test, 12 lines in all.
Less than four hours later a maintainer asked for one thing: the before and
after screenshots the PR template asks for. They added them within the hour,
the PR was approved and labelled `ready-for-merge`, and it merged a day
later. A bot then congratulated them on their first Jenkins core PR.

**What to copy:** fill in every section of the template, screenshots
included, and add a test even for a small fix.

## `git log --author` · will your PR get merged?

In the last 30 days Jenkins merged 77 PRs, 22 of them from 15 different
authors outside the core team (many of the rest are dependency updates).
The median time from opening to merge was about 2 days.

**Bottom line:** small, well-documented fixes from newcomers get merged
here within days.

Rules to know before you open a PR:

- **No CLA.** Use the PR template exactly: the guide warns that PRs which
  remove its sections may be closed without review, because the changelog
  is generated from them.
- **Two approvals, then 24 hours.** A PR with the `ready-for-merge` label is
  merged after about a day if nobody objects. If nobody reviews yours within
  3 days, you may ping `@jenkinsci/core-pr-reviewers`.
- **Inactive PRs are closed.** No activity for a month marks a PR `stalled`;
  another month marks it `proposed-for-close`.
- **AI:** there's no written policy. Disclose AI help in the description and
  make sure you can explain every line.
- **Getting help:** the [Participate page](https://www.jenkins.io/participate/)
  lists the community forum and chat channels.

## `git push` · who this repo is for

Pick Jenkins if you know Java, or use Jenkins at work and have a small
annoyance you'd like to fix. Reviewers are quick and kind, and the welcome
bot is a nice touch. Skip it if you dislike Maven, or want a modern codebase:
parts of core are older than many of its contributors' careers.

- [ ] Run the quick build and start a dev instance with `mvn -pl war hpi:run`.
- [ ] Read the PR template once, end to end, before you write any code.
- [ ] Pick one beginner issue and reproduce it in your dev instance.

## `git log --oneline` · also worth a look

- **[dependabot/dependabot-core](https://github.com/dependabot/dependabot-core)**:
  the logic behind Dependabot's update PRs, in Ruby. All 9 beginner issues
  free; 52 outside PRs merged in 30 days.
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)**: run large
  language models locally, in C/C++. 33 of 35 beginner issues free; median
  merge about 22 hours.
- **[apache/wicket](https://github.com/apache/wicket)**: a component-based
  Java web framework. All 8 beginner issues free; 49 outside PRs merged in
  30 days.
- **[wallabag/wallabag](https://github.com/wallabag/wallabag)**: a
  self-hosted read-it-later app, in PHP. All 5 beginner issues free; median
  merge about 13 hours.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
