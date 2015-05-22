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
* `read-protected` for external read-only user-specific views (`bookings/`, `bookings/<booking_id>/breakdown/`) 
* `read-protected` for internal read-only user specific views (`users/current`) 
* `write` for internal write views (`newsletter/contacts/`, `users/confirm-email/`)