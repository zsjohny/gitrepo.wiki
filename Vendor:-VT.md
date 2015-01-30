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
  <auth username="bestours" password="cs71ds28" />
  <method action="simplesearch" sitename="360youlun.site.***.net" currency="USD" status="Live" type="cruise">
    <searchdetail type="cruise" sid="20851" resultkey="default" adults="2" children="0" startdate="2015-12-01" enddate="2015-12-31"  sitename="360youlun.site.***.net">     
    </searchdetail>
  </method>
</request> 
```

**[[VT Error Codes]]**

## Workflow
### Search
![search workflow](https://www.dropbox.com/s/sur3tsx8cxl8xob/cdraw.png?dl=1)
### Worker
![worker workflow](https://www.dropbox.com/s/xaiaj5nosvso0ig/search%20workflow.png?dl=1)