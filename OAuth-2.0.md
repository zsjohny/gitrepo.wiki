## Technology overview

https://stormpath.com/blog/the-ultimate-guide-to-mobile-api-security/

https://aaronparecki.com/articles/2012/07/29/1/oauth2-simplified

https://tools.ietf.org/html/draft-ietf-oauth-v2-31

http://jwt.io

https://auth0.com/blog/2014/01/27/ten-things-you-should-know-about-tokens-and-cookies/

http://oauthlib.readthedocs.org/en/latest/oauth2/grants/password.html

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
![OAuth2 Client Credentials Flow](http://docs.oracle.com/cd/E39820_01/doc.11121/gateway_docs/content/images/oauth/oauth_client_credentials_flow.png)

1. Client sends a request to get the token:

 ```
 curl -X POST \ 
  -d "grant_type=client_credentials&scope=read" \ 
  -u "<client_id>:<Client secret>" \
  http://yl.dev/oauth2/token/
  
 {
   "access_token": "R0QADMqQQjf2cHYHpAC0Jr5YmAsZFR", 
   "token_type": "Bearer", 
   "expires_in": 36000, 
   "scope": "read"
  }
  ```

2. Client saves token somewhere in local storage and start requesting API resource. Token should be used inside `Authorization` header.

  ```
  curl -X GET \
   -H "Authorization: Bearer R0QADMqQQjf2cHYHpAC0Jr5YmAsZFR" \
   http://yl.dev/api/v1/packages/

  {"count": 12, "next": "http://yl.dev/api/v1/packages/?page=2", "previous": null, "results": [{"departure_date": "2015-07-28", "visible": true, "package_id": "1006305", "sales_end_date": "2015-04-24T04:00:00Z", ...
  }
  ```

3. Resource server will reject request (return 403) once token is expired. In this case client should request another token.

### Mobile client wants to access endpoint within `read-protected` scope (user-specific):
![OAuth2 Password flow](https://docs.oracle.com/cd/E50612_01/doc.11122/oauth_guide/content/images/oauth/oauth_username_password_flow.png)

1. Mobile client asks user to enter credentials (username/email and password)
2. Mobile client requests a token.

  ```
  curl -X POST \ 
    -d "grant_type=password&scope=read-protected& \
        client_id=<client_id>:<Client secret> & \
        username=<username>&password=<password>" \ 
    http://yl.dev/oauth2/token/

  {
    "access_token": "GS0zttymJLXZlelUKA733wzQDAkiGx", 
    "token_type": "Bearer", 
    "expires_in": 36000, 
    "refresh_token": "28PGz1Vt3PfXxLOJFBKYIHTxMAOou9", 
    "scope": "read-protected"
  }
  ```

3. Client saves token somewhere in local storage and start requesting API resource. Token should be used inside `Authorization` header.
4. To refresh the token client should send request like with `refresh_token` 
that was retrieved during authorization access:
  ```
  curl -X POST \
    -d "grant_type=refresh_token& \
        client_id=<client_id>& \
        refresh_token=28PGz1Vt3PfXxLOJFBKYIHTxMAOou9" \
    http://yl.dev/oauth2/token/
    
  {
    "access_token": "EciRoVkM8fiMJNUPqsT9EOBCyiXWEj", 
    "token_type": "Bearer", 
    "expires_in": 36000, 
    "refresh_token": "zIp9LbVuzVAwmTIWSXddp1YKWMSykY", 
    "scope": "read-protected"
  }
  ```

Note: 
* Client id and client secret can be accessed via admin interface. 
* Authorization grant type shall be configured as Resource Owner password based.