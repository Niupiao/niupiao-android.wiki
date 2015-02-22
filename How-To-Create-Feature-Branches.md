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

## Pull and rebase
Often times, other developers will pull their branches into **staging**.
This can seem problematic, but rebasing is a life-saver!

### Scenario
Bob is working on his feature branch.
Alice pulls her feature branch into `staging`.
Bob's feature is now several commits behind `staging`.
```
                     A---B---C bob-feature
                    /
               D---E---F---G staging
```

### Solution
What does Bob do?
```
git checkout staging
git pull
git checkout bob-feature
git rebase staging
```
And voila...
```
                             A'--B'--C' bob-feature
                            /
               D---E---F---G staging
```