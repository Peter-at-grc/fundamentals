# Daily Logs

## 2026-12-15 (Day_02)

> **Day in one line:** I secured my GitHub account with 2FA and learnt how commits, branches, merges and rebases fit together.

### What I did

**1. Account security**

Enabled 2FA on my GitHub account using the Authwin app, with my laptop password as the passkey.

**2. Learn Git Branching**

Completed levels 1 to 4, covering commits, branching, merging and rebase.

**3. GitHub Skills**

Completed *Introduction to GitHub*, which added hands-on knowledge of pull requests.

**4. Practice branch in Fundamentals**

Created a new branch called `Trial_branch` in the Fundamentals repository and made 3 commits on it. It is still open: I will delete it once the pull request is merged successfully.

### What I learnt

**Commits and repositories**

- A commit is a snapshot of the project's state at a given moment.
- A project is a repository: a container for files and folders.

**Branches**

- A branch is a pointer to a specific commit.
- Like commits, branches take almost no memory, so they are lightweight.

**Merging**

A merge creates a special child commit that has two unique parents.

**Rebasing**

Rebase takes a set of commits, copies them and replays them somewhere else. The result is a straight, sequential commit line, so history reads as "came from this, moved to that".

**Command cheat sheet**

| Task | Command |
|---|---|
| Create a branch | `git branch [name_of_branch]` |
| Switch to a branch | `git switch [name_of_branch]` |
| Create and switch at once | `git switch -c [name_of_branch]` |
| Merge a branch into the current one | `git merge [name_of_branch]` |
| Rebase onto another branch | `git rebase [name_of_branch]` |

<details>
<summary>Merge vs rebase at a glance</summary>

| | Merge | Rebase |
|---|---|---|
| Result | One new commit with two parents | Commits replayed in a straight line |
| History | Keeps the branching shape | Looks linear and tidy |

</details>

### Broke

Nothing. Everything is in a stable state.

### Next

- [x] Learn about commit messages and their standards
- [x] Open a pull request for `Trial_branch`, merge it, then delete the branch