# Epic

https://youlun.tpondemand.com/entity/2322

# Resftul API Endpoints

## Live Booking Price Breakdown [#4135](https://youlun.tpondemand.com/entity/4135)

To get `price breakdown` we need to pass to API `grade_key` from grade step and `cabin_key` from room step.
To get `live` breakdown set `cabin_key` argument.

If there is no `cabin_key` breakdown will be not live even if live Cruise Line and live grade is choosen

#####If it's agency site, please pass `is_agency=1` to API

view url: `api/v1/cruises/<cruise_pk>/sailings/<sailing_pk>/grades/<grade_key>/price?cabin_key=<cabin_key>`

```json
{
  "amount": 10992.960000000001,
  "amount_formated": "¥10993",
  "grade_code": "MB",
  "cabin_number": "1008",
  "breakdown_hash": "879502b4b7171b1ed3b3c254eb19e94e",
  "breakdown": [
    {
      "total_cost": 9948,
      "quantity": "2",
      "category": "fare",
      "description": "Cruise Fare",
      "localized_description": "Cruise Fare CN",
      "total_cost_formated": "¥9948"
    },
    {
      "total_cost": 1044.96,
      "quantity": "2",
      "category": "tax",
      "description": "Taxes & Fees",
      "localized_description": "Taxes & Fees",
      "total_cost_formated": "¥1045"
    }
  ]
}
```
### Price breakdown for existing booking
For existing booking price breakdown available by url:

`get /api/v1/booking/breakdown/{booking_id}/`


## Cruise sailings [#2324](https://youlun.tpondemand.com/entity/2324)

list view url: `/api/v1/cruises/:cruise_pk/sailings/`
```json
{
  "count": 7, 
  "next": null, 
  "previous": null, 
  "results": [
    {
      "id": 50728, 
      "url": "...", 
      "arrival": "2015-12-16", 
      "departure": "2015-12-05", 
      "cruise": "...", 
      "dates": "05 Dec - 16 Dec 2015", 
      "has_prices": true, 
      "prices": [
        {
            "status": "sold", 
            "type": "inside", 
            "value_formatted": "\u552e\u7f44", 
            "value": 0.0, 
            "type_formatted": "\u5185\u8231\u623f"
        }, 
        {
            "status": "available", 
            "type": "oceanview", 
            "value_formatted": "\u00a568340", 
            "value": 68340.0, 
            "type_formatted": "\u6d77\u666f\u623f"
        }, 
        {
            "status": "available", 
            "type": "balcony", 
            "value_formatted": "\u00a588140", 
            "value": 88140.0, 
            "type_formatted": "\u9633\u53f0\u623f"
        }, 
        {
            "status": "available", 
            "type": "suite", 
            "value_formatted": "\u00a5135540", 
            "value": 135540.0, 
            "type_formatted": "\u5957\u623f"
        }
      ]
    }, 
    { ... },
    { ... },
    { ... },
    { ... },
    { ... },
    { ... },
  ]
}
```

detail view url: `/api/v1/cruises/:cruise_pk/sailings/:sailing_pk/`

## Cruise cabin grades [#2325](https://youlun.tpondemand.com/entity/2325)

### List view example
url: `/api/v1/cruises/:cruise_pk/sailings/:sailing_pk/grades/`

```json
[
  {
    "id":1231,
    "no_rules":true,
    "agequalifier":"...",
    "military":"...",
    "cabin_code":"A",
    "price":{
      "value": 1232,
      "value_formatted": "¥1232",
      "gratuity": 342
    },
    "cabin":{
      "id":1123,
      "name":"...",
      "description":"...",
      "image_url":"...",
      "code":"...",
      "color":"123123",
      "type":"balcony",
      "deck": {
         "url": "http://ylly.dev/api/v1/decks/11546/",
         "plan_image_url": "http://static0.traveltek.net/cruisepics/local_shipimages/1385732175.jpg",
         "id": 11546,
         "name": "Emerald Deck"
      },
    },
    "rooms_count": 3
  },
]
```

### Detail view example
The problem here that we have to make multiple [getcabins](http://fusionapi.traveltek.net/?viewpage=getcabins&version=0.9) requests: for every grade (we have multiple grades with the same name and linked with different decks). We can consider to use url like `grades/?name=mid-ship inside` to get these at one shot

**Room step UI reference**: https://projects.invisionapp.com/share/YU1M3IOPW#/screens/44747890

url: `/api/v1/cruises/:cruise_pk/sailings/:sailing_pk/grades/:grade_pk`

```json
{
  "id":1231,
  "no_rules":true,
  "agequalifier":"...",
  "military":"...",
  "cabin_code":"A",
  "price":{
    "value": 1232,
    "value_formatted": "¥1232",
    "gratuity": 342
  },
  "cabin":{
    "id":1123,
    "name":"...",
    "description":"...",
    "image_url":"...",
    "code":"...",
    "color":"123123",
    "type":"balcony",
  },
  "rooms":[
     {
          "id":12,
          "cabinno":123,
          "location": "Forward",
          "minguests":1,
          "maxguests":4,
          "guaranteed":true,
          "coordinate_x1": "...",
          "coordinate_x2": "...",
          "coordinate_y1": "...",
          "coordinate_y2": "...",
          "beddescription": "2 Lower Twin Beds - Converted to Queen",
          "deck": {         
            "url": "http://ylly.dev/api/v1/decks/11546/",
            "plan_image_url": "http://static0.traveltek.net/cruisepics/local_shipimages/1385732175.jpg",
            "id": 11546,
            "name": "Emerald Deck"
          }
        },
        { ... }
      ]
    }
  ]
}
```

## Cruise cabins [#2326](https://youlun.tpondemand.com/entity/2326)

nested object inside grades (see above)


## Live parameter for all above APIs [#2343](https://youlun.tpondemand.com/entity/2343)

Workflow:

1. To get live result we're going to match sailing `is_live` attribute. 
2. If `is_live` true Traveltek API call should be triggered inside view.
3. Web model instance will be updated with traveltek data without saving to db.
4. we schedule celery task to save traveltek and web model instances. 
5. updated instances are passed to serializer and live data returned by REST view to client

# AJAX framework

## RESTFul API consumers [#2344](https://youlun.tpondemand.com/entity/2344)

* https://angularjs.org (as REST API consumer and front-end template engine)
* jQuery + [jquery.rest](https://github.com/jpillora/jquery.rest/)
* http://abaaso.com/
* https://github.com/natevw/fermata

## Mocking API responses [#2345](https://youlun.tpondemand.com/entity/2345)

* http://appendto.com/2010/07/mock-your-ajax-requests-with-mockjax-for-rapid-development/
* AngularJS natively support mocking HTTP request through ngMockE2E module: https://docs.angularjs.org/api/ngMockE2E/service/$httpBackend

# Front-end templates

## JS library [#2346](https://youlun.tpondemand.com/entity/2346)

* http://handlebarsjs.com/
* http://mustache.github.io/
* http://icanhazjs.com/

## Django integration

* http://django-jstemplate.readthedocs.org/en/latest/
* https://github.com/carljm/django-icanhaz
* http://django-angular.readthedocs.org/en/latest/index.html

Some discussions about this subject:
* http://www.reddit.com/r/django/comments/1ueyaz/how_to_integrate_angularjs_into_a_single_page_of/

```The search feature of http://base.crcal.org is a small angular app. I found piggy backing on Django templates useful mainly for internationalization and showing/hiding stuff depending on login status.```

## Localization

* angular-gettext (independent Grunt tool -> .po)
* angular-translate (similar to angular-gettext but looks like a pain in the ass)
* Define our angular templates within django templates (need to make sure we can pre-compile them)
* Integrate angular support into django-jstemplate

***

Just leave it here although Evgeny is not agree with this :)
* https://angularjs.org (as REST API consumer and front-end template engine)
* http://django-angular.readthedocs.org/en/latest/index.html (Django integration)

When was Evgeny against AngularJS? :)
* http://blog.kevinastone.com/getting-started-with-django-rest-framework-and-angularjs.html
* https://www.youtube.com/watch?v=Q8FRBGTJ020
* http://blog.mourafiq.com/post/55034504632/end-to-end-web-app-with-django-rest-framework
* https://github.com/blacklocus/angular-django-rest-resource
* https://www.youtube.com/watch?v=i9MHigUZKEM - AngularJS Fundamentals In 60-ish Minutes (MUST SEE)