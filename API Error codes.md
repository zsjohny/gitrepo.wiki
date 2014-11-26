# Error format
```json
{
  "error": 
    {
      "code": "APIException", 
      "description": "Something wrong with a server",
      "message": "User-friendly i18n message external developers can display to their users",
      "info": "any additional info or URL..."
    }
}
```

# Error codes

related feature: https://youlun.tpondemand.com/entity/3215

List of Django Rest exceptions:

| Exception | HTTP Code | Description | Message                           |
|-----------|-----------|-------------|-----------------------------------|
APIException | 500 | Something wrong with a server
Http404 | 404 | Object does not exist (detail view)
ParseError | 400 | Request data can't be parsed (i.e json) 
AuthenticationFailed | 401 | Invalid login/password, token or user inactive (many other cases depend on Auth method used)
NotAuthenticated | 401 | View has permission policy that requires authentication
PermissionDenied | 403 | View/object requires permission, user doesn't have one
MethodNotAllowed | 405 | View has restriction what HTTP methods can be used
NotAcceptable | 406 | Check the acceptable media types (Accept header)
UnsupportedMediaType | 415 | request data can't be parsed due to invalid media type
Throttled | 429 | View has throttle policy and user exceeded the limit

Our custom exceptions:

| Exception | HTTP Code | Description | Message                           |
|-----------|-----------|-------------|-----------------------------------|
LiveDataError | 200 | Something wrong with getting live prices
AjaxRequiredError | 400 | View has restriction, request must be XHR

Additional info to read:
* http://www.django-rest-framework.org/api-guide/exceptions/