# rclone: your first Go PR to the 'rsync for cloud storage'

> Published Nov 29, 2026 as [git log --ai #006](https://gitlogai.substack.com/p/rclone-your-first-go-pr-to-the-rsync). Numbers checked 2026-11-29 12:12 UTC; follow the live links for today's state.

**Today's repo: [rclone/rclone](https://github.com/rclone/rclone)**
61,369★ · picked for its open beginner issues · Go · MIT

## `git status` · scorecard

- **Difficulty:** Easy. Pure Go, one build command, free issues today.
- **Setup time:** about 10 minutes. Installing Go is most of it.
- **Free beginner issues:** 13 of 13 ([live list](https://github.com/rclone/rclone/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee))
- **Time to merge:** about 12 days (median over the last 30 days)
- **Paperwork:** No CLA
- **AI-written code:** allowed if you understand, build and test every line ([policy](https://github.com/rclone/rclone/blob/master/CONTRIBUTING.md))

*Checked Nov 29, 12:12 UTC.*

## `git clone` · what it is

rclone is a command-line tool that copies, syncs and mounts files across
more than 70 cloud storage services: Google Drive, S3, Dropbox, OneDrive,
Backblaze B2 and many more. People use it for backups, for moving terabytes
between clouds, and for mounting a bucket as if it were a local disk.

It's written in Go and led by its original author, with a group of
maintainers for individual backends. Each cloud service is a separate
"backend" behind one shared interface, so most fixes touch one small,
well-tested corner of the code.

## `tree` · where things live

- `fs/sync/` and `fs/operations/`: the copy, move and sync logic that every
  command uses. Many beginner bugs are here.
- `backend/`: one folder per cloud service, such as `backend/chunker/` and
  `backend/s3/`.
- `cmd/`: one folder per rclone command (`copyto`, `ncdu`, `cat`, …).
- `fs/filter/`: include and exclude rules.
- `docs/content/`: the website. Command docs are generated from the `.go`
  files, so edit those instead.
- `fstest/`: the integration test framework. Leave it until later.

## `make` · build it and run the tests

From the [contributing guide](https://github.com/rclone/rclone/blob/master/CONTRIBUTING.md).
Install Go, then:

```bash
git clone https://github.com/rclone/rclone.git
cd rclone
go build
./rclone version
```

Run the tests for the folder you changed, then the quick suite CI runs:

```bash
cd fs/sync
go test -v
cd ../..
make quicktest
```

Some backend tests need a real remote (for example a `TestS3` config).
The guide's testing section explains how.

**Tried it:** a shallow clone took 2 seconds and 64 MB for 2,844 files, with
no submodules. On a recent first-time PR the project's CI ran 9 checks; the
slowest, a build for other operating systems, took 22 minutes.

## `git checkout -b first-pr` · how to get your first issue

rclone doesn't assign issues or use a claim bot. You pick a
[`good first issue`](https://github.com/rclone/rclone/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee),
leave a short note that you're working on it (only if you'll start it this
week), and send a PR.

The newest beginner issues are unusually well written. Each has a
reproduction, the exact wrong behaviour, and often the function at fault:

1. [#10338](https://github.com/rclone/rclone/issues/10338): `copyto` and
   `moveto` with `--name-transform` check the old name but write the new one,
   so they can overwrite the wrong file.
2. [#10195](https://github.com/rclone/rclone/issues/10195): in the `archive`
   backend, moving an object onto its own name deletes it.
3. [#10118](https://github.com/rclone/rclone/issues/10118): in the `chunker`
   backend, a failed chunk copy is ignored and the file ends up truncated.
4. **No code required:** the docs under `docs/content/` take PRs too. Ask
   usage questions on the [rclone forum](https://forum.rclone.org/), not in
   issues.

## `git show` · a real first PR

[#10346](https://github.com/rclone/rclone/pull/10346) was a first-time
contributor's fix for a `good first issue` filed the same morning: `rclone
move` ignored `--name-transform` when it could move a whole directory on the
server in one call. The fix was a few lines in `fs/sync/sync.go`: skip that
shortcut when a name transform is active, as rclone already did for filters.
A new test came with it, 21 lines added in all. The description showed the
command's output before and after the change. Nobody looked at it for 14
days. Then the lead maintainer approved it, calling it a nice fix, and merged it in
a batch with several other first PRs that afternoon.

**What to copy:** show before-and-after output in the description, add a
test, then wait without pinging.

## `git log --author` · will your PR get merged?

In the last 30 days rclone merged 74 PRs, and 69 of them came from 45
different authors outside the core team, a very open ratio for a project
this size. The median time from opening to merge was about 12 days, because
the lead maintainer reviews in batches.

**Bottom line:** a focused fix with a test is very likely to be merged here,
just not quickly.

Rules to know before you open a PR:

- **No CLA.** Start the commit message with the folder you changed, as in
  `sync: fix move ignoring --name-transform`, and add `Fixes #1234`.
- **AI tools are welcome, with a standard.** The policy asks that you
  understand every line, have run `go build` and `make quicktest`, and trim
  the chatty comments AI tools tend to add. Unverified AI PRs "are likely to
  be closed". Point your tool at `AGENTS.md` for the project's style.
- **Big features need an issue first.** Bug fixes can go straight to a PR.
- **Getting help:** the [forum](https://forum.rclone.org/) for questions, the
  issue thread for anything about your fix.

## `git push` · who this repo is for

Pick rclone if you know some Go, or want to learn it, and like precise bugs
with a clear right answer. It's also a good first contribution if you
already use rclone for backups. Skip it if you need a merged PR by a
deadline: two weeks of silence is normal here, not a bad sign.

- [ ] Build rclone and run `go test -v` in `fs/sync`.
- [ ] Reproduce one beginner issue on your machine with two local folders.
- [ ] Write the failing test first, then the fix.

## `git log --oneline` · also worth a look

- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)**: run large
  language models locally, in C/C++. 33 of 35 beginner issues free; median
  merge about 22 hours. It has an AI policy.
- **[wallabag/wallabag](https://github.com/wallabag/wallabag)**: a
  self-hosted read-it-later app, in PHP. All 5 beginner issues free; median
  merge about 13 hours.
- **[truffleruby/truffleruby](https://github.com/truffleruby/truffleruby)**:
  a fast Ruby implementation on GraalVM. 4 of 5 beginner issues free.
- **[vercel/next.js](https://github.com/vercel/next.js)**: the React
  framework, in JavaScript. 10 of 11 beginner issues free, but only 4 outside
  authors were merged in 30 days.

---

*git log --ai: one open source repo a day, and how to make your first
contribution to it. Drafted with AI from public GitHub data; links and issue
status are re-checked before sending. Merged a PR after reading this? Reply
with the link, or with a repo you want covered.*
