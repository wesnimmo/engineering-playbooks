# Git Workflow Playbook

The standard feature loop used on almost every team.

## Every change gets a branch

Even a one-line chore. Committing straight to `main` skips the PR, and the PR is where CI runs and where you review.

## The loop

**Branch → commit → push → PR → green CI → merge on GitHub → switch to main → pull → delete branch.**

```bash
git switch -c feat/short-description     # 1. branch from an up-to-date main
# ...work, commit in small meaningful steps...
git push -u origin HEAD                  # 2. first push of the branch (HEAD = current branch)
```

3. On GitHub: **Compare & pull request**, base `main` ← compare your branch, create the PR.
4. **Wait for CI to go green**, then merge on GitHub. Click **Delete branch** (removes the remote copy).

```bash
git switch main                          # 5. back to main
git pull                                 #    get the merged work
git branch -d feat/short-description     # 6. delete the local branch
git fetch --prune                        # 7. optional: clear stale remote-branch records
```

**Pull before deleting.** Otherwise local `main` doesn't have the merged work yet.

## Before you push: check for stragglers

Run `git status`. Files changed outside the agent's commits (regenerated types, a migration, a doc fix) are easy to leave behind. If the code depends on them, CI fails. Commit the migration and its regenerated types together. A `prepare-pr` skill can run this check for you (see [Working with AI Agents](./working-with-agents.md)).

## Commit messages (Conventional Commits)

| Prefix | Use for |
| --- | --- |
| `test:` | Adding or changing tests (e.g. the failing TDD test) |
| `feat:` | New behavior |
| `fix:` | Bug fix |
| `docs:` | Documentation only |
| `chore:` | Tooling, config, generated files |
| `refactor:` | Restructure without changing behavior |

TDD rhythm: `test:` (red) then `feat:` (green), so the history shows the test came first.

## Merge style: pick one per repo and write it down

| Option | Commits | Effect |
| --- | --- | --- |
| **Create a merge commit** | Kept separate, plus a merge commit | Keeps the step-by-step story |
| **Rebase and merge** | Kept separate, linear history | Keeps the story, cleaner graph |
| **Squash and merge** | Combined into one | Hides the `test:` → `feat:` sequence |

- **State the policy, don't offer a menu.** An agent given two options may pick differently each time. Record the method in `AGENTS.md` (e.g. *"Merge PRs with a merge commit"*).
- **Never squash a branch that has a `test:` then `feat:` pair.** A single-commit branch has nothing to hide, so it doesn't matter there.
- Many teams squash, and that's a valid choice; it trades the step-by-step story for a tidier `main`.
- Enforce it on GitHub: **Settings → General → Pull Requests**, uncheck the methods you don't use.

## Protect `main` in the platform

A rule in a doc ("CI must pass before merging") can be skipped. A platform rule can't. On GitHub, **Settings → Branches (or Rulesets)** for `main`:

- Require a pull request before merging
- Require status checks to pass (select your CI job)
- Block force pushes

With required checks on, the merge button stays disabled until CI passes. That also makes it safer to let an agent push later: the worst it can do is open a PR you decline.

## Check the scope before you commit

```bash
git diff --stat main <branch>      # every file the branch changed vs main
```

If the list has files you didn't expect, stop and find out why before committing or merging. An agent may have touched more than you asked.

## Tell the story with commits

Group changes into commits that read in order, e.g. `feat:` tokens → `test:` (red) → `feat:` component (green) → `docs:` ADR. Stage files by name (`git add <files>`) rather than `git add -A` when splitting. Check the result with:

```bash
git log --oneline main..HEAD      # commits on this branch that main doesn't have
```

## One PR, one change

A PR should do one thing a reviewer can check in one pass. While you work you'll notice other problems (leftover mismatches, a stale doc, a token to rename). **Write them down; don't fix them in this PR.** Each gets its own branch and PR, or at least its own commit with the right prefix:

- `docs:` for docs that now match the repo
- `chore:` for renames that change no behavior (e.g. a token renamed to match its design variable)
- `fix:` for an actual defect

Mixing them hides the real change in the diff and makes a revert take out more than you meant.

## Experiments: compare two approaches fairly

When you're choosing between two ways of doing something, build both and measure.

- **Branch each experiment from `main`, never from the other experiment.** Otherwise the second one inherits the first one's work and the comparison is unfair.
  ```bash
  git switch main && git pull
  git switch -c experiment/approach-a
  # ...build, commit, push...
  git switch main                     # back to the same starting point
  git switch -c experiment/approach-b
  ```
- Same inputs, same checks, same scorecard on both. Keep the scorecard **outside** both branches so they don't conflict.
- Open each as a **draft PR**. A draft can't be merged by accident, CI still runs, and it gives you a link to point at later. **Ready for review** turns a draft into a normal PR.
- Compare side by side:
  ```bash
  git diff experiment/approach-a experiment/approach-b -- path/to/file
  ```
  or on GitHub: `compare/experiment/approach-a...experiment/approach-b`.

## Land the winner on a clean branch

Experiment branches are often messy. Copy the winner's files onto a fresh branch and commit them properly:

```bash
git switch main && git pull
git switch -c feature/clean-name
git restore --source=experiment/approach-b -- <file> <file> ...   # copies files, commits nothing
git status                                                         # they show as changed
```

Then commit in story order, push, PR, merge as usual.

## Close what you don't merge

- Close the losing PR **and** any superseded PR without merging. Leave a comment with the reason and a cross-link: *"Superseded by #12"* or *"Lost the comparison; see ADR 0005."*
- A PR's number is in its title and URL (`.../pull/12`). Typing `#12` in a comment becomes a link.
- Closed PRs keep their commits on GitHub, so nothing is lost.

## `-d` vs `-D`

- `git branch -d` refuses to delete a branch whose work isn't in `main`. Treat a refusal as a warning and confirm the merge first.
- After a **squash** merge, `-d` refuses even though the work is in `main` (the commits look different). Use `-D` only after confirming the PR merged.
- **Experiment branches that were never merged** need `-D`. Safe when the winner's code is already in `main` and the loser is being dropped on purpose.

## Branches on GitHub (the remote)

```bash
git ls-remote --heads origin                   # which branches GitHub actually has
git push origin --delete <branch> <branch>     # delete remote branches
```

If a branch isn't in `ls-remote`, the push never happened.

## What triggers CI

CI runs on whatever the workflow file (`.github/workflows/*.yml`) says, often `pull_request` into `main` and `push` to `main`. A pushed feature branch with no PR may run nothing. Rules in `AGENTS.md` describe policy; they don't start anything.

## Preview deployments per branch

With the repo connected to Vercel, every pushed branch gets its own **Preview Deployment** (draft PRs included, because Vercel reacts to the push). Find the link in the Vercel bot's PR comment or under **Deployments**.

- **Env vars are set per environment** (Production / Preview / Development). If Preview is missing them, the preview breaks while production works.
- Previews require a Vercel login by default (**Deployment Protection**). Share links rather than turning protection off.
- **The Vercel check and the CI check are different.** Vercel = "it built and deployed." CI = "lint, types, tests passed." Read both.

## Vocabulary

"Pull" in conversation often means **pull request**, not `git pull`. "Push but don't pull" usually means *push the branch, but don't merge the PR*.

## When CI is stuck

If runs sit on **Queued** and refreshing does nothing, check the platform's status page (e.g. githubstatus.com) **before** debugging your config. Queued usually means no runner is available, not broken code. After the incident is resolved, cancel and re-run any runs that stay stuck. Don't merge while CI hasn't run.

## The human step

Pushing, opening PRs, and merging can stay manual on purpose. It's a built-in review point before an agent's work reaches the shared repo. See [Working with AI Agents](./working-with-agents.md).
