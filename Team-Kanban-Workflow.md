# Explicit Kanban Workflow

![Team Kanban Workflow](diagrams/kanban.png)

We separate Kanban columns by work and queues and we never move back, only forward.

In order to accommodate rework we added two states:

1. "Fix code" after code review
2. "Fix bugs" after testing

Those cases we try to avoid and treat as high priority, 
so if it happens we need to fix them immediately and not work on anything else until they go to next state. 
QA/reviewer should be ready to switch and re-test/re-review so we can move them forward quickly.

For any other WIP that we have to "abandon" in those cases we can move it to "Stuck" column 
so we can clearly see that it's "waiting" because of a context switch and such issues. T
his will make "pain" caused by rework more visible to the team.

If a story have bugs it should stay "Fix bugs" column while bugs are going through the process.

## To Do (Open)

This state is a backlog, items here are still being prepared by the Product Managers and UX designers.

## Planned (Queue)

These User Stories are considered Ready for Dev so you can pick any Story on top of this column to work on.

## In Progress (Work)

Here are all the Stories that are currently in progress.

When a Developer takes a story in progress he should:

* Assign it to yourself
* Estimate it if it wasn’t estimated already (Effort field)
* Set Team Iteration to current
* Make sure Dev, PM, QA assigned
* Ask the Owner (PM) if you need any clarification on the requirements
* Create and assign your own tasks under the story

This is where 80%+ of the work of each story is happening, you'd rather spend longer time "In Progress" than later
in "Fix Code" or "Fix Bugs".

## Stuck (Wait)

This is a universal state for everything that got put on hold for any of the following reasons:

* Context switch (had to switch to something urgent and more important like "Fix Bugs" or "Fix Code")
* Too much WIP (if one developer has more than one item "In Progress" everything but one item should be "Stuck")
* Blockers (item has impediments, unresolved dependencies or blockers)

We want to avoid cards going and staying in this state.

## Ready for Review (Queue)

This is a queue for cards ready for Code Review. Reviewer should pull cards in review from this column and 
after move to "Fix Code" or "Ready to Merge".

We don't want a lot of items stay in this queue for an extended period of time (30m+).

Before asking for review you want to:

* Merge latest develop into your feature branch
* Deploy on your personal staging
* Run unit tests
* Create a pull-request on GitHub
* If UI involved send a link on Slack to #ui channel for review
 
## In Review (Work)

This is when Reviewed is reviewing the code (Pull-request).

If reviewer can (and should) also read the User Story description and Test Cases, test on staging (actually run the 
Test Cases from the story).
 
Once review is finished and if no problems with the code need to move it to "Ready to Merge".

If problems with the code found need to leave comments on the pull-request, communicate to Developer and move it to "Fix Code".

## Fix Code (Work)

As much as possible we want to avoid this state and if something goes here it's a high priority and urgency for 
everyone involved.

Developer should move anything else "In Progress" to "Stuck" and start fixing code.

Reviewer should be available for a second review when Developer needs it.

The goal is to leave this state as soon as possible.

Once the code is fixed it's moved to "Ready to Merge".

## Ready to Merge (Queue)

It's a queue for cards with pull-requests ready to be merged.

In this state Developer:

* sync feature branch with develop and resolve conflicts if necessary
* make sure all tests are passing (UT, FT, AT)
* merge to develop
* wait for staging deployment and make sure the story is ready for testing

## Ready for Testing (Queue)

This is a queue for QA Engineers to pull cards "In Testing". Testers should pull cards in review from this column and 
after move to "Fix Bugs" or "Launchpad".

We don't want a lot of items stay in this queue for an extended period of time.

## Fix Bugs (Work)

As much as possible we want to avoid this state and if something goes here it's a high priority and urgency for 
everyone involved.

Developer should move any other stories "In Progress" to "Stuck" and start fixing bugs.

If bugs are created under the user story they go through the same process (In Progress -> Review -> Testing) while the 
actual User Story stays in "Fix Bugs".

Tester should be available for a second re-test when Developer needs it.

The goal is to leave this state as soon as possible.

Once the code is fixed it's moved to "Launchpad".

## Launchpad (Queue)

Here are all the cards ready to be deployed to Production. 

We shouldn't leave them here for a long time, we should be able to release cards often so it's better to initiate 
deployment rather fast.

Once Production is deployed whoever did the deployment should move all User Stories from Launchpad to Deployed and 
all Bugs from Launchpad to Done (as QA team doesn't have to verify those bugs in Production).
This should be done for all teams (A & B).

## Deployed (Queue)

This queue is for story acceptance by PM.
 
At this point PM reviews the story in Production and if it's accepted moves it to Done.

If it's not accepted for some reason (bugs, implemented not per spec, etc...) he can create bugs and move it back to 
"Fix Bugs". But ideally this should NEVER happen and we should avoid this as much as possible.

We don't want a lot of items stay in this queue for an extended period of time (30m+).
If things get stuck here Developer should ping PM on Slack to escalate this process.