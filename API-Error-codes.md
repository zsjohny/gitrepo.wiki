# Error codes

related feature: https://youlun.tpondemand.com/entity/3215

List of Django Rest exceptions:

| Exception | HTTP Code |
|-----------|-----------|
APIException | HTTP_500_INTERNAL_SERVER_ERROR
Http404 | HTTP_404_NOT_FOUND
ParseError | HTTP_400_BAD_REQUEST
AuthenticationFailed | HTTP_401_UNAUTHORIZED
NotAuthenticated | HTTP_401_UNAUTHORIZED
PermissionDenied | HTTP_403_FORBIDDEN
MethodNotAllowed | HTTP_405_METHOD_NOT_ALLOWED
NotAcceptable | HTTP_406_NOT_ACCEPTABLE
UnsupportedMediaType | HTTP_415_UNSUPPORTED_MEDIA_TYPE
Throttled | HTTP_429_TOO_MANY_REQUESTS

Our custom exceptions:

| Exception | HTTP Code |
|-----------|-----------|
LiveDataError | HTTP_200_OK
AjaxRequiredError | HTTP_400_BAD_REQUEST