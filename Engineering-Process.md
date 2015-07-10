# Engineering Process

[Old Google Doc](https://docs.google.com/document/d/1GqvCNfQzFKs8eOvcgl9K98_HoWrCT-n4p00RtQDMuNA/edit) (for reference)

## Introduction

We’re using [ScrumBan](http://www.continuousagile.com/unblock/scrumban.html) as our Agile method of choice. 
It’s more like KanBan but with weekly iterations like Scrum and less meetings/process overload.

More info in the Product Management Process document.

## Development Workflow

We’re using [Target Process](https://youlun.tpondemand.com/) to manage all development tasks.

On the Kanban board all the development is happening. 

You can filter it by team, project or even personal.

Generally you can pick any task you think you can do from the top of the backlog and assign to yourself. 
Or ask your team lead to assign tasks. Just try to choose tasks that best suit your skills.

### Priority

"Fix ASAP" bugs always come as highest priority. After that product User Stories and then Engineering stories.

But don't start a new item if you still have anything "In Progress", "Fix Code" or "Fix Bugs".

## Kanban Board

This is the main board where we track all work for all projects, 
there’s also a Personal Kanban view where you can track your own work.

See [[Team Kanban Workflow]]

![Team Kanban Workflow](diagrams/kanban.png)

## Git Workflow

Normally we're using [GitFlow workflow](https://www.atlassian.com/git/workflows#!workflow-gitflow) with [Feature Branches](https://www.atlassian.com/git/workflows#!workflow-feature-branch).

Pull from upstream (develop branch) often to keep it up to date.

### Branch naming

* Feature branches start with “feature/” prefix
* Maintenance branches start with “hotfix/” prefix
* Release branches start with “release/” prefix
* add project code and task/story number to branch name as below:

    - feature/ENG/345-cool-feature
    - hotfix/WEB/444-new-bug
    
### Pull requests

Once your feature is ready for merging into upstream, create a pull-request to develop branch. 
When your feature is merged delete the feature branch from remote.

### Smart Commits

You can (and should) use Target Process git integration in your commit messages to reference the entity (story/task) 
you’re working on and time spent. For example:

`#323 Docstrings fixed time:1 comment:have a look at this refactoring`

## Code Review

We should always review each other’s code, usually within the same team.

When you create a pull-request (PR) provide the TargetProcess (TP) link and a link where your branch can be tested onto your personal staging environment. Then assign it to the appropriate senior:

* Sergey - [light-it](https://github.com/light-it)
* Dmitriy - [magicjohnson](https://github.com/magicjohnson)
* Lucian - [lucianovici](https://github.com/Lucianovici)

Reviewer’s checklist:
* Unit and/or Functional Tests are provided and passes for the new or adjusted code.
* All tests are passing on that branch. We’re using github comment triggers:
 - ok to test
 - ok to FT
 - ok to AT
* Good design (approach, code structure, naming conventions).
* [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself).
* i18n: Any text displayed to the end user must be translated.
* Clean code and meaningful names.
* Verify that functionality and UI/UX are as specified. (onto owner’s personal staging env)

Reviewer will mark PR (set label) after review as:

* ‘reviewed’ if further fixes are needed, (implies adding comments).
* ‘ready to merge’ if everything seems to be OK. 
* Reviewer can also merge PRs, if 100% confident that the code is following the standards mentioned above.

‘reviewed’ PR needs to be handled by the owner and only when all the suggestions and questions are taking into consideration (fixed/answered/clarified) the owner can mark the PR as ‘need review’. After that the reviewer will know to do a final code review.

Even if it’s not ideal the process can be repeated as many times as necessary.

A final review will be performed by our top manager, Evgeny - [littlepea](https://github.com/littlepea), who can filter PRs by ‘ready to merge’ label. Additional comments may be added, but if everything is fine, he will merge it or approve for merging (then you can merge it yourself).

You should merge on GitHub, so if there are conflicts merge develop into your feature branch first, resolve conflicts on your branch and then merge your PR on GitHub. 

If you want a specific person to review your code mention her/him in your PR. For example in DevOps team if Andrii creates a PR he assigns it to the TL but instead of posting in the team channel can just mention Marius:

[add the figure here]


