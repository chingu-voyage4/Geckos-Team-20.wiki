# Common Commands

## Creating/switching to/deleting branches

* `git branch <branch-name>` -- create a new branch `<branch-name>`. This does not automatically switch you (check out) this new branch, just creates it.

* `git checkout <branch-name>` -- switch to another, existing branch

* `git checkout -b <branch-name>` -- create a new branch and immediately check out that branch.

* `git branch -d <branch-name>` -- delete a branch. You can't delete a branch you're currently on, so you need to checkout another branch first.
  - If git determines that you may lose some changes that haven't been committed by deleting a branch, it will give you a warning. If this command successfully runs, you can rest assured you haven't lost any changes.

* `git fetch --prune` -- remove any local upstream-tracked branches that have been removed from the remote repository. If you submit a pull request and delete the feature branch after merging it into your main code, you could run this command to clean up your local repository.

## Staging/committing/pushing

* `git add <filename>` -- stage a specific file for committing

* `git add -A` -- stage everything that has been modified since the last commit for committing.

* `git commit` -- create a new commit (save point) of everything that has been staged. This will open a terminal editor like "vi" for you to write in a commit message.

* `git commit -m "<commit message>"` -- create a new commit and provide a commit message all in one. This will not open a terminal editor, since you provided the commit message inline with the commit command.

* `git push` -- push all new commits since the last push to the remote repository. This assumes you've already pushed this branch before. If you haven't...

* `git push -u <remote-name> <branch-name>` -- pushes a branch called `<branch-name>` for the first time to the remote called `<remote-name>`, and sets up remote tracking for that branch (with the -u flag). Typically this command will look something like `git push -u origin navbar`.


## Merging/fixing conflicts

## The Workflow

## Reference