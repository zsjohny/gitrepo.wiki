
## Release 71 

## 1. Ad Hoc Request:
Two Ad Hoc request(4 pts), both are OK. 
Though from the metrics point of view, the second one has 0 flow efficiency. 
* https://youlun.tpondemand.com/entity/11991 10/23 data support
* https://youlun.tpondemand.com/entity/11729 工行专题

## . Low flow efficiency 
The major reason is the deployment is blocked by issues in pre-production and cannot deplopy production.

Affected US:
* https://youlun.tpondemand.com/entity/10712
* https://youlun.tpondemand.com/entity/10714
* https://youlun.tpondemand.com/entity/10771

## . Low Quality Analysis  

https://youlun.tpondemand.com/entity/10771
the quality score is not bad, but one fact is in bug fixing state, specs are updated, so actually the fix bug covering the effort to address the new specs. 

https://youlun.tpondemand.com/entity/10396 (the last last iteration) 
This US both low overall quality score and flow efficiency.
Developer was strictly following specs, but unfortunately doing additional work which is not necessary. 

##  Good Thing:
* Dylan has really better performance and he is recognized in the retrospective meeting by the whole team. 
* The team finished planned US in time. 

##  Things Need to Improve:
* The team will improve to meet the projected project progress in the coming iterations. 

## Action Items:

* Keep attention on #sentry channel in Slack (All) 
* Check browser console when testing on staging or pre-production
Especially for front-end developers, turning on  browser console while in development and UT are important to capture issues. 
* Still need to have the mindset to raise questions/comments whennever you feel not sure (or feel not comfortable about the spec.) 
* For github pull request, update label on time
* For github pull request, before merging, make sure check the labels in right status