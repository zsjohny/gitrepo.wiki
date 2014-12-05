# Background
We're using the gitflow workflow, but please be sure to read and understand the basic common flows from these articles:

https://www.atlassian.com/git/tutorials/comparing-workflows/
http://nvie.com/posts/a-successful-git-branching-model/

# Develop branch
This is the our default integration branch.
Each push on this branch triggers a [staging](staging.ylly.io) deploy with [jenkins](http://ci.ylly.io/).

# Feature or Story branches
These are commonly use for normal development flow.
## Naming conventions (TODO)
## How to use?
(TODO)
# Hotfix branches
(intro TODO)
## Naming conventions (TODO)
## How to use?
1. Create a branch from **master**.
2. After you have fixed the bug and everything is committed, merge it back into master by pull requesting it from github.
3. Merge **develop** into **your** branch. (resolving conflicts there)
4. Merge **your** branch into **develop** manually.