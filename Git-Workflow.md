# Background
We're using the gitflow workflow, but please be sure to read and understand the basic common flows from these articles:

- https://www.atlassian.com/git/tutorials/comparing-workflows/
- http://nvie.com/posts/a-successful-git-branching-model/

# Develop branch
This is our default integration branch.
Each push on this branch triggers a [staging](staging.ylly.io) deploy with[jenkins](http://ci.ylly.io/).

# Master branch
Our _production ready_ state code by convention is kept in this master branch.
Each iteration, once a week, we release and merge develop into master, then deploy master to our production server. 

# Feature or User Story branches
These are commonly used for normal development purposes.
## Naming conventions (TODO)
## How to use?
1. Create a new branch from **develop**.
2. Implement the Story, commit your work to **your** new branch.
3. Push **your** branch to origin (remote).
4. Create a pull request using github, so that other developers can review your code.
5. If your branch can't be merged, due to merging conflicts, then merge **develop** into **your** branch, resolving conflicts on **your** branch.
6. Merge **your** branch back into **develop** from github, once it passes the code review.

# Hotfix branches
These are used when we want to create a quick patch or fix for the current production code, that lives on **master** branch.
 
## Naming conventions (TODO)
## How to use?
1. Create a new branch from **master**.
2. Fix the bug and commit your work to **your** new branch.
3. Push **your** branch to origin (remote).
4. Create a pull request using github, with the intention of merging into **master**, so that other developers can review your code.
5. Merge **your** branch back into **master** from github, once it passes the code review.
6. Merge **develop** into **your** branch, resolving conflicts on **your** branch, if any.
7. Merge **your** branch into **develop** manually.