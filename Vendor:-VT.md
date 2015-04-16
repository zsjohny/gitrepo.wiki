# VT Portals

* [VT documentation site](http://fusionapi.traveltek.net/)
* [VT Support Portal](https://support.traveltek.net/index.pl)

# VT Support

When we have an issue with VT (iSell or Fusion API) we file a ticket in [VT Support Portal](https://support.traveltek.net/index.pl).
QA Team will follow up on it ask other people to participate in discussion on specific tickets if necessary.

## Escalation Process

Below are the key contact points within VT for Support Issues and escalations should response times not be meeting your expectations (our descriptions of ticket severities are displayed at point of ticket creation).

* 1st Escalation Contact :- [John Walker](mailto:john@traveltek.net), Client Services Manager M: +44 (0) 7972 499821  DDI: +44(0)355 598170
* 2nd Escalation Contact :- [Graeme Ogston](mailto:graeme@traveltek.net), General Manager Development & Support M: + 44(0) 7971 230358  DDI: + 44 (0) 1355 598187
* 3rd Escalation Contact :- [Kirsty Orr](kirsty@traveltek.net), Deputy MD M: +44 (0) 7866 982351 DDI: +44 (0) 1355 598180

We also have a direct dial to our onsite support team : +44 (0) 1355 598199

Your point of contact for content is [Alan Anderson](mailto:Alan@traveltek.net) and the escalation for content is [Kirsty Orr](kirsty@traveltek.net); I understand that Philip is already liaising with Alan on a needs basis.

For any implementation issues you can liaise with the contact escalation points as noted above with the addition of [Leanne Woolvine](mailto:leanne@traveltek.net) who is the Team Manager.
Our General Manager for Development & Support, Graeme Ogston, is working closely with the team to ensure that we provide the level of expected service.  In addition to this, our Client Services Manager, John Walker,  will arrange with you to conduct a monthly service review meeting for the next 3-months and based on success of such we will then move this to a quarterly service review meeting.  John will contact you directly to set up a suitable day and time for the review meetings to be held..

# VT API

[Basic search XML](http://fusionapi.traveltek.net/?viewpage=testharness&version=0.9):

```xml
<?xml version="1.0"?>
<request>
  <auth username="xxxx" password="xxxx" />
  <method action="simplesearch" sitename="360youlun.site.***.net" currency="USD" status="Live" type="cruise">
    <searchdetail type="cruise" sid="20851" resultkey="default" adults="2" children="0" startdate="2015-12-01" enddate="2015-12-31"  sitename="360youlun.site.***.net">     
    </searchdetail>
  </method>
</request>
```
### How to find certain cruise in VT API
1. Find cruise that you want to get from VT
http://staging.ylly.io/cruises/7-nights-italy-tunisia-spain-france-18-27385/

2. You need a codetocruiseid of it. Go to admin/web/sailing and search by cruise id
http://staging.ylly.io/admin/web/sailing/?q=27385

3. A codetocruiseid is VT ID in _traveltek_ column:
VT ID: 806891

4. Now go to VT's Test Harness: http://fusionapi.traveltek.net/?viewpage=testharness&version=0.9

You can search for this cruise by **simplesearch** and then perform **getcabingrades** to get info.
Startdate and enddate should be within your sailing departure date.

This is where we are getting most of the data currently. 
```xml
<?xml version="1.0"?>
<request>
  <auth username="xxxx" password="xxxx" />
  <method action="simplesearch" sitename="360youlun.site.traveltek.net" currency="USD" status="Live" type="cruise">
    <searchdetail type="cruise" sid="20851" resultkey="default" adults="2" children="0" startdate="2015-03-23" enddate="2015-03-23"  sitename="360youlun.site.traveltek.net" codetocruiseid="806891">     
    </searchdetail>
  </method>
</request>
```

==========================
5. For get cabin grades set **sessionkey** from search result. You'll get only one cruise, so **resultno** should be always the same:
```xml
<?xml version="1.0"?>
<request>
     <auth username="xxxx" password="xxxxx" />
    <method action="getcabingrades" sessionkey="08430535-3B3Cl4A20-9A79-18F55EF421E3" resultno="302_0.0" />
</request>
```



Now you get list of grades and itinerary of sailing.

6. You can use **getcruisecontent** to get Cruise Details, but currently we are not using this, but going to use very soon. **getcruisecontent** is simpler:
```xml
<?xml version="1.0"?>
<request>
  <auth username="xxxx" password="xxxx" />
  <method action="getcruisecontent" sitename="360youlun.site.traveltek.net"  codetocruiseid="806891" />
</request>
```


Here you don't have prices, though...



**[[VT Error Codes]]**

## Workflow
### Search
![search workflow](https://www.dropbox.com/s/sur3tsx8cxl8xob/cdraw.png?dl=1)
### Worker
![worker workflow](https://www.dropbox.com/s/xaiaj5nosvso0ig/search%20workflow.png?dl=1)

# Data Updates
We have a bunch of tasks scheduled, that are keeping our database up-to-date.

**Dayily** tasks:
* A/B Sailings and Prices update*

**Weekly** tasks:
* Ship Content Update
* Cruise Line Update
* Region List Update
* Cruise Itinerary
* Outdated Sailings Removal

Schedule configuration:
https://github.com/360youlun/youlun/blob/develop/cruise2/settings/celery_conf.py

_* A update - update sailings for next 12 months, B update - update sailing for next 6 month and for 12th-18th months. So we keeping in daily touch half a year of data, and 1.5 year data for in 2 days touch._

## Manual Force Update
In a case when we want to immediately update some data, that we are collecting with tasks, we can force update from Admin interface.

For **Cruises**, **Cruise Lines**, **Ships** and **Sailings** we have _Update action_, that allows to manually update instance.

Select objects, that you want to update, choose "Update selected" action
![update action](http://s29.postimg.org/5hmip9v9j/cruise_update.png)

On the Action page there is live data from VT. To confirm update press `Update` button on the bottom-left.