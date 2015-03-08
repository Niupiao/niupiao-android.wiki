Feature branches will be off of the **staging** branch. 

# Stay in sync with your parent branch
You will frequently want to sync your feature branch with **staging**.  

## Pull before you branch off
This requires you to work off of the latest branch of **staging**.  

If you're checking out the **staging** branch for the first time:
```bash
git checkout -t origin/staging
```

Otherwise, just check it out (i.e., switch to it):
```bash
git checkout staging
```

and then pull it
```bash
# shorthand for:
# git pull origin staging
# provided that staging is an upstream branch
git pull
```

## Merge before you submit a pull request
Often times, you will be working on your feature and by the time you submit a pull request, **staging** will have changed (since other developers may have pulled their branches into **staging**).

Here's the situation:
Bob is working on his feature branch.
Alice pulls her feature branch into `staging`.
Bob's feature is now several commits behind `staging`.
It looks like this:
```
                     A---B---C bob-feature
                    /
               D---E---F---G staging
```

There are two solutions to this problem.

### Option 1: Merge
```
git checkout staging
git pull origin staging
git merge bob-feature
```
This is sub-optimal because it circumvents the need for a pull request (since the git-merge will directly modify **staging**).

### Option 2: Rebase, Squash, Cherry-Pick, and Force Push
Say Bob finds himself in the following situation:
```
                     A---B---C bob-feature
                    /
               D---E---F---G staging
```

He can make a new branch **bob-feature2** which has exactly the same commits as **bob-feature**, that looks like
```
                             A---B---C bob-feature2
                            /
               D---E---F---G staging
```
by running the following commands
```bash
# Get the latest changes
git checkout staging
git pull origin staging

# Make the new branch
git checkout -b bob-feature2

# Cherry-pick the commits from the old feature branch
# If you can't remember what commit hashes are, then you have to:
# git checkout bob-feature
# git log --abbrev-commit --pretty=oneline
# git checkout bob-feature2

# It's cherry-picking time!
# A is the hash of the first commit you want to pick
# C is the hash of the last commit you want to pick
# Do not omit the up-caret!
git cherry-pick A^..C

# Optional: run interactive rebase, to squash the commits
# Will run on last 3 commits
git rebase -i HEAD~3

# Push the new feature branch to origin
git push -u origin bob-feature2

# Delete old feature branch from remote
git push origin :bob-feature

# Delete old feature branch from your local repo
git branch -D bob-feature
```

If you performed the optional rebase (and squash commits A, B, and C into just A'), then the repo will look like
```
                             A' bob-feature2
                            /
               D---E---F---G staging
```