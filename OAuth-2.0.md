## Technology overview

https://stormpath.com/blog/the-ultimate-guide-to-mobile-api-security/

https://aaronparecki.com/articles/2012/07/29/1/oauth2-simplified

https://tools.ietf.org/html/draft-ietf-oauth-v2-31

http://jwt.io

https://auth0.com/blog/2014/01/27/ten-things-you-should-know-about-tokens-and-cookies/

## Django Packages to integrate OAuth2 into project

http://django-oauth-toolkit.readthedocs.org

http://getblimp.github.io/django-rest-framework-jwt/

## Scope design

OAuth providers scope design examples: https://brandur.org/oauth-scope

design used in heroku looks very nice and simple, so we can reuse it

what we can have in our project:
* `read` for external read-only views (cruises, sailing, packages, ships etc...) 
* `read-protected` for external read-only user-specific views (`bookings/`, `bookings/<booking_id>/breakdown/`) and for internal read-only user specific views (`users/current`) 
* `write` for internal write views (`newsletter/contacts/`, `users/confirm-email/`)



## Flows

### Mobile client wants to access endpoint within `read` scope:

1. Client sends a request to get the token:

```
curl -X POST \ 
  -d "grant_type=client_credentials&scope=read" \ 
  -u "<client_id>:<client>" \
  http://yl.dev/o/token/

{
   "access_token": "R0QADMqQQjf2cHYHpAC0Jr5YmAsZFR", 
   "token_type": "Bearer", 
   "expires_in": 36000, 
   "scope": "read"
}
```

2 Client saves token somewhere in local storage and start requesting API resource. It should place retrieved token into a headers

```
curl -X GET \
   -H "Authorization: Bearer R0QADMqQQjf2cHYHpAC0Jr5YmAsZFR" \
   http://yl.dev/api/v1/packages/

{"count": 12, "next": "http://yl.dev/api/v1/packages/?page=2", "previous": null, "results": [{"departure_date": "2015-07-28", "visible": true, "package_id": "1006305", "sales_end_date": "2015-04-24T04:00:00Z", ...
}
```