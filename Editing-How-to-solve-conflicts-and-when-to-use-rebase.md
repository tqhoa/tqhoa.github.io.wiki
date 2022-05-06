## Overviews
This document describes that how you solve conflicts and when you should use rebase command after you finish your each tasks.

* `git rebase` should be used only on local. If you use the command with already pushed branches, the branch status will be messed up. So DO NOT USE `rebase` on pushed work branches
* If no conflicts happen on your work branch, you don't need to get changes from develop branch. You should just merge your code as it is without rebasing
* When you create a pull request, github tell you conflicts will occurs. So in the case, before you creating pull request, you have to solve the conflicts on your local wit rebase command
* If conflicts happen after creating pull request, merge changes from develop into your work branch and solve conflicts on your local. Then the commits can be merged on pull request.

-----

Now imagine you finish your task and try to push your code with `feature` branch and create pull request...

### Case1: No conflicts
When you create pull request, you can know whether conflicts exits or not on the creating page before creating.
If there are no conflicts, you can just create the pull request and don't need to do anything further like rebase or merge.

### Case2: Conflicts happen before creating pull requests
If you get know conflicts happen before creating pull request, solve the conflicts with rebase command on your local.
(This way is the one we have done so far)
These are the procedure:

1. Delete the pushed `feature` branch (rebase command should not be used with already pushed branch)
2. Make develop branch latest
3. Checkout `feature`
4. Rebase `feature` to develop
5. Solve conflicts
5. Push `feature` branch
6. Merge pull request on github page

```
git checkout develop
git pull
git checkout feature
git rebase develop
(resolove conflicts)
git push origin feature
```

### Case3: Conflicts happen after creating pull requests
If you get know conflicts happen after creating pull request, solve the conflicts with `merge` command on your local.
(This way is `option1` on [reference](https://qiita.com/unaginokabayaki/items/50d047f584f65acc901e) page)
These are the procedure:

1. Make `develop` branch latest
2. Merge `develop` into work branch
3. Solve conflicts
4. Push `feature` branch
5. Merge pull request on github page

```
git checkout develop
git pull
git checkout feature
git merge develop
(resolove conflicts)
git push origin feature