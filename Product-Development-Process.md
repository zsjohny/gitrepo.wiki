# Projects Portfolio

TBD...

# Requests

TBD...

# Roadmapping

Roadmapping is useful to by providing a high-level projection of coming releases, particularly for stakeholders and other non-technical personnel. Once all features have been created and business value assigned, we can begin roadmapping.

## Phases & Quarters

To project features among different quarters, we are splitting features into “phases.” For example, the “must have” user stories from various “features” will become a MVF (Minimal Viable Feature) And the rest of them will be split into another feature for the next phase and moved to another Quarter. Together all features for different phases are grouped under an Epic.

While “Phase 2” items technically contain user stories from the same overall “Feature” they are part of the next quarterly projection because they have a lower business value (not “must have” for MVF).

## Features Prioritization

All the features from all project should be prioritized against each other based on Business Value, ROI and ultimately Stakeholders decision.
ROI is a good universal metric for prioritization but other factors can affect the priority, ex: dependencies, stakeholders feedback, common sense, etc…

# Feature Planning

![Feature Planning Workflow](http://www.websequencediagrams.com/files/render?link=amQKU89QDIpsLf7uGBCo)

Before features development starts we need to "groom" them to make sure they are ready. Features go through the following stages of planning:

* New (Todo)
* Planned
* Research
* Grooming
* UX Phase
* Review
* Estimation
* Dev Ready

## Feature Research

Before going into details PMs need to collect all the necessary information for the feature and make sure the team has enough background and description about each feature.
This also includes discussions and feedback from stakeholders.
UX Designer should participate in those discussions as much as possible.

## Feature Backlog Grooming

Once initial research is done all User Stories for the feature should be created, prioritized and can be broken down into multiple phases if necessary.
For all the User Stories that stay in the feature Acceptance Criteria should be added.

## UX Phase

See [UI/UX Process](https://github.com/360youlun/ui/wiki/UI-UX-Process) wiki

## Review

To ensure the quality of product requirements before estimation each feature should be reviewed by Developers and QA.
Requirements should be complete, logical, consistent and can be interpreted in only one way.

Review should be conducted face-to-face with all participants involved.

### Review checklist:

* Feature description is clear and complete
* Feature switch added (if needed)
* UI-spec attached
* UI-spec makes sense (clear, logical and complete)
* UI-spec doesn't conflict with Acceptance Criteria
* All stories are groomed
* All Acceptance Criteria make sense (logical, existing context, clear outcome, specification by example)
* Acceptance Criteria don't conflict with UI-spec
* All stories follow the [INVEST](http://guide.agilealliance.org/guide/invest.html) principle (Important!)

### Review participants:

* PM
* Team Lead (or CTO)
* QA Engineer (of the team the feature is assigned to)

## Estimation

Estimation is organized by PM with the whole team to make sure all the stories are split and estimated and the whole team is clear on the requirements.

## Dev Ready

After UX Phase and a review with the Dev team (or CTO) a feature is considered Dev Ready and will be developed by the assigned team when it's on the top of the features backlog.

Before we move a feature to this state we need to check off all the items in [Definition of Ready](https://github.com/360youlun/youlun/wiki/Definition-of-Done#definition-of-ready) checklist.

# Features and Teams

* Each feature is developed by only one team
* Any team potentially can work on any feature
* Once we decide which team will work on a feature it goes to a specific PM of that team and he will continue grooming the stories
* Feature can be assigned to a team at any stage of planing, not necessarily at Dev Ready

# Feature Development

![Feature Development](http://www.websequencediagrams.com/files/render?link=cSvbCUreWUeme0Wh59-N)

When a team is ready to start a new feature they take the one on top of the feature backlog (roadmap) and start developing the stories from that feature.
Once a team starts working on the feature they focus on that feature only (or two features maximum at the same time) to deliver the stories as soon as possible and switch to the next feature.
When all user stories from the feature are Done and no must-fix defects left the feature should be demoed to stakeholders and considered Done.
After that the team can switch to the next feature.

# Feature Testing

After all User Stories are Released we need to do the following testing and collect feedback before we can launch it:

* QA Regression
* UAT (User-Acceptance Testing)
* Demo to Stakeholders and the Company

# Launchpad

When feature is ready to launch we move it to Launchpad where it's waiting to be unveiled to the public by PM (using a feature switch).

Before we can launch a feature we need to check off all the items in [Definition of Done](https://github.com/360youlun/youlun/wiki/Definition-of-Done#definition-of-done) checklist.