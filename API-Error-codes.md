# Error codes

related feature: https://youlun.tpondemand.com/entity/3215

List of Django Rest exceptions:

| Exception | HTTP Code | Description                       |
|-----------|-----------|-----------------------------------|
APIException | HTTP_500_INTERNAL_SERVER_ERROR | Something wrong with a server
Http404 | HTTP_404_NOT_FOUND | Object does not exist (detail view)
ParseError | HTTP_400_BAD_REQUEST | Request data can't be parsed (i.e json) 
AuthenticationFailed | HTTP_401_UNAUTHORIZED | Invalid login/password, token or user inactive
NotAuthenticated | HTTP_401_UNAUTHORIZED | View requires authentication
PermissionDenied | HTTP_403_FORBIDDEN | View/object requires permission, user doesn't have one
MethodNotAllowed | HTTP_405_METHOD_NOT_ALLOWED | View has restriction what HTTP methods can be used
NotAcceptable | HTTP_406_NOT_ACCEPTABLE | Check the acceptable media types (Accept header)
UnsupportedMediaType | HTTP_415_UNSUPPORTED_MEDIA_TYPE | request data can't be parsed due to invalid media type
Throttled | HTTP_429_TOO_MANY_REQUESTS | View has throttle policy and user exceeded the limit

Our custom exceptions:

| Exception | HTTP Code | Description |
|-----------|-----------|-------------|
LiveDataError | HTTP_200_OK | Something wrong with getting live prices
AjaxRequiredError | HTTP_400_BAD_REQUEST | View has restriction, request must be XHR