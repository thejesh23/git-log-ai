# How not to get your PR closed

Maintainers are short on time, and in 2026 many of them are buried in pull
requests nobody can explain. A maintainer of the Godot game engine has called
AI-generated PRs draining and demoralizing for the team ([The Register](https://www.theregister.com/2026/02/18/godot_maintainers_struggle_with_draining/)),
and some projects now close outside PRs without reading them. Every guide in
**git log --ai** assumes you will not add to that pile. This page is the
standing checklist.

## Before you write code

1. **Read CONTRIBUTING and the AI policy first.** Each guide links both. If
   the project asks for a CLA, a sign-off line, or an AI disclosure, that is
   not optional.
2. **Claim one issue, and only if you'll start it this week.** If your plans
   change, say so on the issue and release it. An issue you hold and don't
   work on blocks someone else.
3. **Ask before building something nobody asked for.** A new feature or a big
   refactor without an issue is the PR most likely to be closed.

## While you work

4. **One fix, one PR.** Small PRs get reviewed. Leave formatting and renames
   out unless they are the fix.
5. **Run the tests on your machine, and add one.** A fix with a test next to
   it tells the reviewer you understood the problem.
6. **Use AI as a tutor, not a ghostwriter.** Ask it to explain the code. Then
   write the change so that you can defend every line in review. If you can't,
   don't send it. If the project asks you to disclose AI help, disclose it.

## When you open the PR

7. **Write the description yourself.** Three short parts: what changed, why,
   and how you tested it. Link the issue ("Fixes #123").
8. **Answer review within a couple of days.** Push fixes as new commits, reply
   to each comment, and say thanks. Reviewers remember people who finish.
9. **Be patient, then polite.** Wait a week before asking for a review, and
   ask once. No "+1" comments, no tagging maintainers by name, no chasing them
   on social media.

## What gets you ignored or blocked

- Commenting "can I take this?" on ten issues in one evening.
- Opening the same typo-fix PR in many repositories.
- Pasting an AI answer as a review reply.
- Arguing with a "no". Thank them and move on; there are thousands of other
  projects.

## Never opened a pull request?

Practise somewhere safe first. [first-python-contribution](https://github.com/thejesh23/first-python-contribution)
is a practice repo where a bot checks your first pull request and merges it
when it's right, so you learn fork, branch, commit, and PR before a real
maintainer is on the other end.

*Got a habit that should be on this list? Reply to any git log --ai email.*
