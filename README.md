# Git Hygiene

A practical guide to keeping Git history clean: how to write commits worth
reading, fold corrections into the commits that were wrong, and rewrite history
without destroying anyone's work.

Treat the commit log as documentation that outlives the review that produced it.
Every rule here serves one end: a history that reads linearly, explains itself,
and carries no noise — no merge commits, no "address feedback" entries, no
revisions that leave the build broken.

**Contents**

- [Commit Messages](#commit-messages)
- [Atomic Commits](#atomic-commits)
- [Fixing an Existing Commit](#fixing-an-existing-commit)
- [Cleaning Up History](#cleaning-up-history)
- [Moving Commits to Another Base](#moving-commits-to-another-base)
- [Pushing Rewritten History](#pushing-rewritten-history)
- [Pull Requests](#pull-requests)
- [Recovery](#recovery)
- [Recommended Config](#recommended-config)

Examples use `origin/main` as the integration branch and `origin/staging` as a
secondary one. Substitute your own.

## Commit Messages

### Title

Cap it at 50 characters, start with a capital, and phrase it as an instruction
the commit carries out: `Add`, `Change`, `Update`, `Remove`, `Fix`, `Resolve`.
Someone scanning `git log --oneline` should grasp the change from this line and
nothing else.

Placeholder titles are not acceptable. "Code review changes", "minor changes"
and "minor fixes" describe how the commit came about, not what it does — name
the change itself.

### Description

Skip a line after the title, then wrap the body at 72 characters. It should
cover:

- What changed, and what that affects.
- The reasoning behind the change.
- Test results, where they are relevant.

Write the context into the message rather than pointing elsewhere for it. A
ticket link is not a substitute — `git log` should stand on its own.

## Atomic Commits

One commit, one logical change.

- **Size:** Narrow each commit to a single concern.
- **Noise:** Leave unrelated refactoring and whitespace out of the diff. When
  such changes are needed, give them their own commit.
- **Stability:** Every commit must leave the code in a working state.
- **Separation:** Commits tackling different problems belong apart.

The message is the test. If yours needs an "and" to describe two unrelated
things, it is really two commits:

| | Commit message |
|---|---|
| ❌ | `Fix thing A and thing B` |
| ✅ | `Fix thing A` |
| ✅ | `Fix thing B` |

## Fixing an Existing Commit

Never add a commit like "fix typo" or "address review". Fold the correction into
the commit that was wrong.

### Choosing the tool

| Situation | Use |
|---|---|
| Fixing `HEAD`, nothing pushed yet | `--amend` |
| Fixing an older commit | `--fixup` |
| PR is under review | `--fixup` (always) |

`--amend` rewrites immediately and requires a force push, so it is unusable once
a PR is under review. Fixup commits defer the rewrite: the reviewer sees each
one as a discrete response to their comment, and the history is squashed clean
only after approval.

### `git commit --amend`

Rewrites the commit at `HEAD` right now. `--no-edit` keeps the existing message;
drop it to also edit the message.

```bash
git add forgotten-file.py
git commit --amend --no-edit
```

### `git commit --fixup=<hash>`

Creates a new commit titled `fixup! <title of the target commit>`. Nothing is
rewritten yet — it is a marker that a later autosquash rebase will fold into
`<hash>`.

```bash
git add corrected-file.py
git commit --fixup=981fffd
```

Prefer `--fixup=<hash>` over hand-writing the `fixup! ` prefix. The marker is
matched against commit **subjects**, so duplicate titles are ambiguous; if that
happens, hand-write an abbreviated hash instead — `fixup! 981fffd`.

### The `--fixup` variants

| Command | Staged changes | Message |
|---|---|---|
| `--fixup=<hash>` | committed into target | kept |
| `--fixup=amend:<hash>` | committed into target | replaced |
| `--fixup=reword:<hash>` | ignored, left staged | replaced |

Both `amend:` and `reword:` open your editor at commit time, prefilled with the
target's current message; what you save becomes that commit's message after the
rebase. Both require Git 2.32+.

**`--fixup=amend:<hash>`** — corrects the code *and* the message of an older
commit in one step. Use it when the original message no longer describes what
the commit does once your correction lands.

```bash
git add src/auth.py
git commit --fixup=amend:981fffd
# editor opens with 981fffd's message; save your revised version
```

**`--fixup=reword:<hash>`** — corrects only the message, changing no code. It
implies `--allow-empty` and `--only`, so anything already staged is ignored and
left staged:

```bash
git add src/parser.py                # work in progress, stays staged
git commit --fixup=reword:981fffd    # empty commit; src/parser.py untouched
```

### Squash commits (older equivalent)

`squash!` predates `amend!` and does the same job, except the messages are
concatenated and you trim them during the rebase instead of writing the final
message up front. Use it if you are on Git older than 2.32.

```bash
git commit --allow-empty -m "squash! Add a new feature"
```

## Cleaning Up History

### `git rebase --autosquash --interactive <base>`

Replays `<base>..HEAD` and collapses every marker commit into its target.

- `--interactive` opens the todo list in your editor before anything runs.
- `--autosquash` pre-arranges that list: each `fixup!` / `squash!` / `amend!`
  commit is moved directly beneath its target and given the right action.

```bash
git rebase --autosquash --interactive origin/main
```

The editor opens already arranged — review it, then save to execute:

```
pick     981fffd Add a new feature
fixup    c24491b fixup! Add a new feature
pick     041c401 Add another thing
pick     03c9685 Update the docs
fixup -C 7b3e912 amend! Update the docs
```

Result: `c24491b` folds into `981fffd` keeping its message, `7b3e912` folds into
`03c9685` replacing its message, and the two stray marker commits disappear.

**Markers only match inside the replayed range.** If the target commit is older
than `<base>`, autosquash cannot see it — the marker stays a plain `pick` and
survives into your history as a stray `fixup!` commit. Choose a base far enough
back to cover the target.

**`--autosquash` is not `--autostash`.** The names are nearly identical but the
jobs are unrelated: `--autostash` stashes your uncommitted work, runs the
rebase, then reapplies it — useful when you are mid-change and do not want to
stash by hand. They compose:

```bash
git rebase --autosquash --autostash -i origin/main
```

### Todo list commands

The todo list is a script executed top to bottom. Each line says what to do with
one commit.

| Command | Effect |
|---|---|
| `pick` | Replay as-is. Reordering these lines reorders history. |
| `drop` | Discard the commit. |
| `reword` | Replay, but open an editor for the message. |
| `edit` | Replay, then stop so you can change files or split the commit. Resume with `git rebase --continue`. |
| `squash` | Fold into the commit above; editor opens with **both** messages. |
| `fixup` | Fold into the commit above; this commit's message is **discarded**. |
| `fixup -C` | Fold into the commit above; **this** commit's message wins, no editor. |
| `fixup -c` | Same as `-C`, but opens the editor. |

The four folding commands treat the diff identically — they differ only in whose
message survives. Uppercase `-C` is silent, lowercase `-c` prompts, matching
`git commit -C` / `-c`.

You edit these by hand in the todo list. Given a branch with a typo'd message, a
debug commit to delete, and a commit that needs splitting:

```
reword 981fffd Add a new feautre        # fix the typo in the title
pick   041c401 Add another thing
drop   03c9685 Add temporary debug logs # remove entirely
edit   7b3e912 Add parser and formatter # stop here to split in two
```

**`exec`** runs a shell command at that point and halts the rebase if it exits
non-zero. Use it to enforce the "working state at every commit" rule
mechanically rather than by hope — `--exec` adds it after every commit:

```bash
git rebase -i --exec "npm test" origin/main
```

### Pausing and resuming

An `edit` line, a failed `exec`, or a conflict stops the rebase partway. Three
commands control what happens next:

```bash
# After making your changes at an `edit` stop or resolving a conflict:
git add .
git rebase --continue

# Skip the current commit entirely (e.g. its changes are already applied):
git rebase --skip

# Give up and restore the branch exactly as it was before the rebase:
git rebase --abort
```

`--abort` is a complete undo and always safe. Use it the moment a rebase turns
into a conflict mess rather than fighting through it.

## Moving Commits to Another Base

### `git rebase --onto <newbase> <cut-point> [<end>]`

Plain rebase uses one argument to decide both which commits move and where they
land. `--onto` separates them:

- `<newbase>` — where the commits land.
- `<cut-point>` — everything **after** this commit moves. Exclusive.
- `<end>` — end of the range, defaults to `HEAD`.

```bash
git rebase --onto origin/staging <cut-point>
```

```
              A---B---C   ← HEAD                o---o---T
             /                        →                 \
o---o---o---T                                            X---Y---A'---B'---C'
             \                                                            ↑ HEAD
              X---Y   ← origin/staging
```

`A`, `B` and `C` are replayed onto `origin/staging`. `T` does **not** move — it
is the boundary, not the first item.

### Controlling how many commits move

There is no flag for this — the count follows from where you put the cut point.
For the history `o---o---T---A---B---C` with `C` at `HEAD`:

| Cut point | Commits replayed |
|---|---|
| `T` | A, B, C |
| `A` | B, C |
| `HEAD~3` | A, B, C |
| `C^` | C only |

`<hash>^` means that commit's parent, so naming `^` **includes** the commit
itself in the move. `HEAD~3` counts three commits back.

Always confirm the range before running the rebase — this prints exactly what
will move, and nothing else:

```bash
git log --oneline <cut-point>..HEAD
```

### Ranges not ending at `HEAD`

The third argument sets the end of the range, replaying `<start>` through
`<end>` inclusive and ignoring anything after `<end>`:

```bash
git rebase --onto origin/staging <start>^ <end>
```

Git checks that third argument out first. If it is a branch name the branch
moves with it; if it is a raw hash you land in **detached HEAD** — no branch
points at the replayed commits. Create one before doing anything else:

```bash
git switch -c <new-branch-name>
```

### Non-contiguous commits

`--onto` moves a contiguous range only. To relocate scattered commits, apply
them individually onto the target branch with `cherry-pick`, which copies a
commit's changes as a new commit:

```bash
git switch staging
git cherry-pick 981fffd 03c9685 7b3e912
```

If the set is mostly contiguous with a few exclusions, prefer an interactive
`--onto` and `drop` what you do not want:

```bash
git rebase -i --onto origin/staging <cut-point>
```

Commits already present on the new base are skipped automatically by patch-id,
so a change cherry-picked there earlier will not be applied twice.

## Pushing Rewritten History

Rebasing gives every replayed commit a new hash, so your branch and its remote
have diverged. A normal push refuses this, because from Git's side you are
discarding commits that exist on the remote:

```
! [rejected]  feature -> feature (non-fast-forward)
```

After a deliberate rebase that is exactly what you want, so the check has to be
overridden. Use this form:

```bash
git push --force-with-lease --force-if-includes origin <feature-branch>
```

| Flag | Behaviour |
|---|---|
| `--force` / `-f` | Overwrites the remote unconditionally, with no checks. |
| `--force-with-lease` | Overwrites **only if** the remote is still where you last saw it. |
| `--force-if-includes` | Additionally requires that you integrated the remote's tip, not merely fetched it. |

**`--force`** cannot tell a commit you deliberately rewrote from one a colleague
pushed ten minutes ago — both are simply history on the remote that is missing
locally, and both are destroyed without warning. Reserve it for branches that
are unambiguously yours alone.

**`--force-with-lease`** is a compare-and-swap against your remote-tracking ref
(`refs/remotes/origin/<branch>`), which records the remote's position as of your
last fetch. If someone has pushed since, the push is rejected and nothing is
lost:

```
! [rejected]  feature -> feature (stale info)
```

**`--force-if-includes`** closes a real gap in that check. The lease is only as
good as your last fetch, and *any* fetch refreshes it — including background
fetches from your IDE — which can silently disarm the protection. This flag
additionally verifies that the remote's tip is reachable from your local
history, i.e. that you actually incorporated their work rather than merely
observing it. Requires Git 2.30+.

**Use `--force-with-lease` in place of `-f` everywhere.** It succeeds in exactly
the cases `-f` should succeed and blocks the ones that would cost someone their
work.

## Pull Requests

- **Addressing comments:** Use a commit to address each conversation on the PR.
- **Unnecessary commits:** Avoid commits like "review changes" or "minor fixes".
  Use `--fixup` instead.
- **Rebase:** Regularly rebase your feature branch onto the main branch to avoid
  merge commits.
- **Force push:** Do not force push to a PR branch during reviews. Accumulate
  `fixup!` commits while the PR is open, then squash them once after approval.
- **Resolve conversations:** Only mark a conversation resolved once the reviewer
  is satisfied.

### Standard flow

```bash
# 1. Update your base
git fetch origin

# 2. Work — fix review comments as fixup commits, never as new commits
git commit --fixup=<hash>

# 3. After approval, collapse the fixups and rebase onto the base
git switch <feature-branch>
git rebase --autosquash --interactive origin/main

# 4. Push the cleaned history
git push --force-with-lease --force-if-includes origin <feature-branch>
```

## Recovery

Rewriting history never destroys the originals immediately. The **reflog** is a
local record of every position `HEAD` has held — including the state your branch
was in before a rebase — and entries survive 90 days by default.

```bash
git reflog
```

```
caeb1d8 HEAD@{0}: rebase (finish): returning to refs/heads/feature
3320dec HEAD@{1}: commit: Add another thing
981fffd HEAD@{2}: commit: Add a new feature
7f2a1c4 HEAD@{3}: checkout: moving from main to feature
```

Find the entry from just before the rebase and point your branch back at it:

```bash
git reset --hard HEAD@{2}
```

This recovers your own lost work. It does **not** recover commits a force push
destroyed on the remote — those survive only in the reflog of whoever authored
them, which is why `--force-with-lease` matters.

> **Warning:** Only rewrite history that has not been shared — commits you have
> not pushed, or a branch that is exclusively yours. Rewriting a shared branch
> breaks everyone else's history.

## Recommended Config

```bash
# Apply --autosquash automatically on every interactive rebase
git config --global rebase.autoSquash true

# Make --force-with-lease always imply --force-if-includes  (Git 2.30+)
git config --global push.useForceIfIncludes true

# Always reapply uncommitted work around a rebase
git config --global rebase.autoStash true

# Shorthand for the safe force push
git config --global alias.pushf "push --force-with-lease --force-if-includes"
```

## Version Requirements

Most of this works on any modern Git. Two sections need newer versions:

| Feature | Minimum |
|---|---|
| `--force-if-includes`, `push.useForceIfIncludes` | Git 2.30 (Jan 2021) |
| `--fixup=amend:`, `--fixup=reword:`, `fixup -C` | Git 2.32 (Jun 2021) |

Check with `git --version`. On older Git, use `squash!` commits in place of
`amend!` and plain `--force-with-lease` for pushes.

## License

[CC BY 4.0](LICENSE) — use it, adapt it, share it with attribution.
