# Personal Intel Mac builds from upstream releases

Keep `master` as a mirror of `herdrdev/herdr-app`. Keep `personal` as a
linear series of your own commits, including the Intel workflow. For each
release you want to build, start a separate `build/v<version>` branch at
the upstream tag and replay those commits in order.

## Local setup

The `personal-base` branch marks `1180a5c`, the parent of the first
personal commit. In a fresh clone, recreate the marker once.

```sh
git branch personal-base 1180a5c
```

Keep this marker fixed while adding changes to `personal`. Check the
patch series with `git log --reverse --oneline personal-base..personal`.
Avoid merging `master` into `personal` so the range stays limited to your
own changes. Run `./scripts/sync-fork` from `personal` when you want to
refresh the mirror.

The [Intel workflow](.github/workflows/personal-macos-intel.yml) triggers
on pushes to `build/v*`. Keep its commit in the personal patch series
so each release branch inherits it.

## Build a release

Commit the changes you want to ship on `personal` first. The replay uses
commits, so local edits such as the current tab-pinning work need a commit
before they can go into a build.

From the main checkout, run the release helper with the upstream tag.

```sh
./scripts/build-from-tag v0.1.18
```

The helper fetches the exact tag from upstream into
`refs/tags/upstream/v0.1.18`, creates `build/v0.1.18` in the sibling
worktree `../herdr-app-v0.1.18`, and cherry-picks
`personal-base..personal` there. Your development checkout stays in
place. The push is a separate step after review.

If a cherry-pick stops, open the release worktree and run `git status`
to see the conflicted files. Resolve them there, stage the resolutions,
and run `git cherry-pick --continue`. Use `git cherry-pick --abort` in
that worktree to abandon the replay.

The two existing personal commits replayed cleanly on `v0.1.18`. A trial
replay of the tab-pinning edits hit one conflict in `defaults/AGENTS.md`
because a paragraph next to the new pin instructions was added after the
tag. Keep the release's text and add the pin instructions.

Check the upstream tag's `.github/workflows/release.yml` for its Rust and
Zig versions. For `v0.1.18`, Rust `1.95.0` and Zig `0.16.0` already
match the Intel workflow. Adapt the versions on the release branch if
an older tag needs different tooling.

Review the replay and push only the release branch.

```sh
git -C ../herdr-app-v0.1.18 log --reverse --oneline upstream/v0.1.18..HEAD
git push --no-follow-tags -u origin build/v0.1.18
```

In the [fork's Actions tab](https://github.com/pcarion/herdr-app/actions),
open **Personal macOS Intel build** for that branch. Download the
**herdr-app-macos-x86_64** artifact. It contains
`herdr-app-macos-x86_64.tar.gz` with the Intel `Herdr.app`.

For another build of the same tag, run
`./scripts/build-from-tag v0.1.18 2` to create `build/v0.1.18-r2` in its
own worktree. The same trigger picks it up, and the original build branch
stays available.
