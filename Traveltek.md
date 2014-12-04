## Traveltek Portals
Traveltek documentation site: http://fusionapi.traveltek.net/

Traveltek support site: https://support.traveltek.net/index.pl

## Traveltek API
Basic search XML (http://fusionapi.traveltek.net/?viewpage=testharness&version=0.9):

```xml
<?xml version="1.0"?>
<request>
  <auth username="bestours" password="cs71ds28" />
  <method action="simplesearch" sitename="360youlun.site.traveltek.net" currency="USD" status="Live" type="cruise">
    <searchdetail type="cruise" sid="20851" resultkey="default" adults="2" children="0" startdate="2015-12-01" enddate="2015-12-31"  sitename="360youlun.site.traveltek.net">     
    </searchdetail>
  </method>
</request> 
```

**[[Traveltek Error Codes]]**

## Workflow
### Search
![search workflow](https://www.dropbox.com/s/sur3tsx8cxl8xob/cdraw.png?dl=1)
### Worker
![worker workflow](https://www.dropbox.com/s/xaiaj5nosvso0ig/search%20workflow.png?dl=1)