## Rebasing

Do this method when you have commits, BUT do NOT want to overwrite the commits of the other collaborator(s).

**git fetch** - This will grab a copy of what's been committed to Github.

**git rebase origin/BRANCH_NAME_HERE** - This will begin the process of rebase (Rewrite of history)

If there are merge issues:

**git mergetool**


##Reset your branch to a the origin's commits

Do this method when you believe that your branch is behind and do not have commits, OR when you need to reset to the origin version of the branch.

**git fetch** - This will just ensure that you all the new commits

**git reset --hard origin/BRANCH_NAME_HERE**

There shouldn't be any issues - This is because your local branch will be overwritten by the target branch (origin/BRANCH_NAME_HERE)
