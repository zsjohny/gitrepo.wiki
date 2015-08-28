# Background
We're using the gitflow workflow, but please be sure to read and understand the basic common flows from these articles:

- https://www.atlassian.com/git/tutorials/comparing-workflows/
- http://nvie.com/posts/a-successful-git-branching-model/

# Git Branches
We strongly recommend to use powerful tools we have available for branch management. e.g. SourceTree, PyCharm, GitHub website or app etc.

## Naming conventions
All our branches except **develop** and **master** should respect the following pattern:
`{TYPE}/{TP_PROJECT_ID}/{TP_ID}-{NAME}`

- TYPE: Branch type can be: feature, bug or hotfix.
- TP_PROJECT_ID: [TargetProcess](https://youlun.tpondemand.com) Project ID (abbreviation) - all capital letters.
- TP_ID: TargetProcess Issue (Card) ID.
- NAME: A short and meaningful name describing branch's purpose.

We're using `-` (hyphens) symbol between words and `/` (slash) symbol to separate type, project id and the name. Do not use any other symbols! We agreed to use only letters and numbers.

Here are some examples:

* feature/WEB/2990-basic-package-info
* hotfix/API/3409-alternate-value-in-cruise-search
* feature/ENG/712-web-models-refactoring
* bug/WEB/789-header-style-fix

## Develop branch
This is our default integration branch.
Each push on this branch triggers a [staging](http://staging.ylly.io) deploy with [jenkins](http://ci.ylly.io/).

## Master branch
Our _production ready_ state code by convention is kept in this master branch.
Each iteration, once a week, we release and merge develop into master, then deploy master to our production server. 

## Feature and Bug branches
These are commonly used for normal development purposes to create new features or to fix some bug(s) that aren't urgent to be deploy into production.

### How to use?
1. Create a new branch from **develop**.
2. Implement the Story or fix the Bug, commit your work to **your** new branch.
3. Push **your** branch to origin (remote).
4. Create a pull request using github, so that other developers can review your code.
5. If your branch can't be merged, due to merging conflicts, then merge **develop** into **your** branch, resolving conflicts on **your** branch and push.
6. Merge **your** branch back into **develop** from github, once it passes the code review.

## Hotfix branches
These are used when we want to create a quick patch or fix for the current production code, that lives on **master** branch.

### How to use?
1. Create a new branch from **master**.
2. Fix the bug and commit your work to **your** new branch.
3. Push **your** branch to origin (remote).
4. Create a pull request using github, with the intention of merging into **master**, so that other developers can review your code.
5. Merge **your** branch back into **master** from github, once it passes the code review.
6. Merge **develop** into **your** branch, resolving conflicts on **your** branch, if any. Then push **your** branch.
7. Create a new pull request using github, but this time with the intention of merging into **develop** (the default option) then merge **your** branch into **develop** from github. Also, add a comment pointing out the pull request URL reviewed and approved that has been already merged into **master**.

**NOTE**: For bug fixes that aren't urgent (hot) or are not related to the production code, follow the steps described on `Feature or User Story branches`, but use a different branch name prefix: `bug/`.

# Git Commits
We appreciate light commits with fewer changes if possible. We encourage to commit often (at least one commit in two hours of work).
 
## Commit message
Ideally the commit messages should be seen as a work-log where a summary of what has been done is available.

Use one line commit message and if possible no more than 70 characters. We're using `smart commit messages`, so that TargetProcess can automatically register working time directly on the card. The commit message should contain 3 parts: 

`#TP_ID COMMIT_MSG, TP_TIME`

* TP_ID: TargetProcess Issue (Card) ID.
* COMMIT_MSG: Meaningful message describing what you changed/added.
* TP_TIME: The time you spent in hours.

Examples:
- `#4857 Updated colour with LESS variable, time:0.1`
- `#4946 Added comparison operations for 'Number' type, time:1`
- `#1234 Added UTs for services, time:2`

## Merging commits
- A merging commit cannot contain anything else beside the actual merge changes.
- A merging commit that resolved some conflicts must contain the filenames where conflicts occurred.
- Powerful tools mentioned above can help a lot with a visual way of resolving conflicts side-by-side.
- When there is a need to merge another branch into yours, but there is still uncommitted work, you can commit or stash your work, then merge, maybe resolve conflicts, then commit the merge alone, so that you can continue working on your up-to-date branch. If you previously stashed your work, now is the time to un-stash it.

Example of commit messages for merging commits:

`Merge remote-tracking branch 'remotes/origin/develop' into bug/BS/4787-fix-commission-layout`
```
Merge remote-tracking branch 'origin/bug/CBW/4376-missing-room-data' into bug/CBW/4376-missing-room-data

Conflicts resolved:
    applications/web/views_base.py
    data/sql/empty_db.sql

```

# External Resources

* https://atom.io/docs/v0.186.0/contributing#git-commit-messages