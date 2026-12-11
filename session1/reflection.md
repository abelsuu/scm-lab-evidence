# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?

A commit history is a full record of every change made to the project: what changed, who changed it, when, and why (from the commit message). This helps with maintenance because:

- **Tracing bugs:** if something breaks, I can use `git log` and `git diff` to find the commit that caused it, instead of guessing.
- **Undoing mistakes safely:** I can go back to an older working version (`git revert` or `git checkout <commit>`) without losing other work.
- **Understanding the code:** a new maintainer can read the history to see why a decision was made, not just what the code does now.
- **Accountability and auditing:** each change is linked to a person and a reason, which matters for configuration management and change control.

For example, in my own repository, commit `2b1f710 Add .gitignore` shows exactly when and why I stopped secrets and log files from being tracked, and `65a10f1 Add teammate file` shows the change that came from a second clone and was pulled back into my copy.

Clear, small commits with good messages make the history useful. Vague messages like "update" make it much less useful.

## Q2. Git vs GitHub

| | Git | GitHub |
|---|---|---|
| What it is | A version control tool | A website/hosting service for Git repositories |
| Where it runs | Locally on my computer | Online (in the cloud) |
| Needs internet? | No | Yes |
| Main job | Tracks changes, makes commits, branches, merges | Stores a remote copy, supports collaboration (pull requests, reviews, issues) |
| Made by | Linus Torvalds (open source) | GitHub Inc. (owned by Microsoft) |

In short: Git is the version control system. GitHub is one place to host Git repositories and collaborate on them. I can use Git without GitHub, but GitHub depends on Git. Pull requests are a GitHub feature, not a Git command.

My two repositories show the difference: `skills-introduction-to-github` was created and changed entirely on the GitHub website (branch, commit, pull request and merge in the browser), while `scm-lab-evidence` was created and committed locally with Git commands and only appeared on GitHub after I ran `git push`.

## Q3. Why use a branch and pull request instead of changing main?

- **Keeps main stable:** main should always hold working code. Working on a separate branch means unfinished or broken changes don't affect it.
- **Isolation:** I can try out a feature or fix without disturbing other people's work, and delete the branch if the idea doesn't work.
- **Review before merging:** a pull request lets teammates read the changes, comment, and catch mistakes before anything reaches main.
- **Change control:** the PR records what was changed, why, who approved it, and when it was merged, which is exactly what configuration management requires.
- **Easier rollback:** if a merged change causes problems, it's easy to find and revert because it came in as one PR.

Committing directly to main skips all of these checks, so one bad commit can break the project for everyone.

## Q4. Which commands changed only my computer, and which changed GitHub?

**Changed only my computer (local):**

- `git init`: created a new local repository
- `git config`: set my name and email
- `git status`, `git log`, `git diff`: only showed information and changed nothing
- `git add`: moved changes to the staging area
- `git commit`: saved a snapshot to my local history (it does not upload anything)
- `git branch`, `git switch` / `git checkout`: created and moved between local branches
- `git merge`: merged branches locally
- `git clone`: downloaded a copy of the GitHub repo to my computer (it reads from GitHub but only changes my computer)
- `git pull` / `git fetch`: brought GitHub's changes down to my computer (only my local copy changed)

**Changed GitHub (remote):**

- `git push`: uploaded my local commits/branch to GitHub
- Creating the repository on the GitHub website
- Opening, reviewing, and merging the pull request on GitHub

**Key point:** nothing reaches GitHub until I `git push`. A commit is local until it's pushed.

## Concept table (corrected)

| Concept | Correct meaning | Common misconception | Example |
|---|---|---|---|
| Repository (repo) | A project folder whose full change history is tracked by Git | "It's just a normal folder" | `git init` |
| Working directory | The files I'm currently editing on my computer | "Editing a file saves it in Git" | editing `README.md` |
| Staging area | Where I choose which changes go into the next commit | "git add saves the change permanently" | `git add README.md` |
| Commit | A saved snapshot of staged changes, with a message, in local history | "Committing uploads to GitHub" | `git commit -m "Add intro"` |
| Branch | A separate line of development that points to a series of commits | "A branch is a copy of the whole project folder" | `git switch -c feature-login` |
| HEAD | A pointer to the commit/branch I'm currently on | "HEAD is the newest commit on GitHub" | `git log` shows `HEAD -> main` |
| Merge | Combining the changes from one branch into another | "Merging deletes the other branch" | `git merge feature-login` |
| Remote / origin | A copy of the repo hosted elsewhere; origin is the default name for it | "origin is the same as main" | `git remote -v` |
| Clone | Downloading a full copy of a remote repo (with history) to my computer | "Clone just downloads the latest files" | `git clone <url>` |
| Push | Sending my local commits to the remote (GitHub) | "Push happens automatically after commit" | `git push origin main` |
| Pull | Fetching remote changes and merging them into my local branch (fetch + merge) | "Pull only downloads and doesn't change my files" | `git pull` |
| Pull request (PR) | A GitHub request to review and merge one branch into another | "A PR is a Git command" | opened on GitHub |
