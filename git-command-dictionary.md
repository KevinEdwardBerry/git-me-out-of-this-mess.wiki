**`-n or --dry-run (options for some commands)`** => It is good practice to do a dry-run on commands that have that option. For example, running a `git clean -xdf` will remove all untracked (ignored) files from the working tree (file system). Adding `-n` (i.e. `git clean -nxdf`) will do a try run first to let you know what would actually happen so you can preview changes before you actually removed files from your system.

**`working tree (not a command)`** => directory/file structure

**`index (not a command)`** => staging area

**`commit-ish (not a command)`** => anything that can identify a commit (e.g. branch name, tag, HEAD[~^@][number], SHA, etc.)

***


**`git reflog`** => log of changes to HEAD

**`git reflog mybranch`** => log of changes to the branch named "mybranch"

**`git reflog stash`** => same as `git stash list` but displays the abbreviated commit SHA as well

**`git cherry-pick commit-ish`** => apply the changes of a specific commit. This is handy when you want only specific changes from another branch

**`git rebase --onto new-base old-base [tip-of-new-base]`** => move commits around. This can be used to remove a commit (slightly faster than `git rebase --interactive`), move commits from wrong branch to correct branch (slightly faster than `git cherry-pick HEAD@{5} HEAD@{4} HEAD@{3}`), or rebasing against the correct branch, etc.

***


**`git reset --hard commit-ish`** => move HEAD to commit-ish including working tree and index (discards everything in staging area). **NOTE: all uncommitted work will be lost forever. Remember: uncommitted work is the just about the ONLY thing git cannot help you recover from.**

**`git reset --soft commit-ish`** => move only the HEAD to commit-ish (all diffs in staging area and working tree get added to the index). This is a good way to squash recent consecutive commits or even split up a large amount of work into smaller commits with `git add --interactive` (using `git reset` first see next entry)

**`git reset`** => default is `--mixed` which resets the index (i.e. things added with `git add` are removed from index but changes remain in working tree). This is handy if you decide to commit more granular work (commits should respect the Single Responsibility Principle as much as possible).

***

**`git add --interactive`** => allows you to choose precisely what you want to add to the index (staging area)
[more on add interactive](http://www.lightproclaimers.com/wp/?p=182)

**`git bisect start`** => start a bisect (helpful for finding when a bug was introduced into the repo)
[more on the bisect process](http://www.lightproclaimers.com/wp/?p=179)

***


**`git branch newbranch`** => make a new branch named "newbranch" that points to where HEAD is currently. This is helpful when you want to backup the current state of your branch. This is helpful when working on the wrong branch or otherwise are about to change history on the current branch.

**`git checkout -b newbranch`** => like `git branch newbranch` except you are checking out the branch at the same time it is created. We do this all the time when starting a new feature, but this can also be used when you are in a detached HEAD state (to make a branch from the current commit) or if you just want to make an experimental branch.

***

**`git checkout -`** => checks out the prior commit-ish that you checked out (using `git checkout commit-ish`). This is **very** helpful when switching between two branches or getting back to a branch when checking out a "headless" commit.
