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
APIException | 500 | Something wrong with a server | 服务器错误，请稍后再试。
Http404 | 404 | Object does not exist (detail view) | 您请求的内容并不存在。
ParseError | 400 | Request data can't be parsed (i.e json) | 无效的数据。
AuthenticationFailed | 401 | Invalid login/password, token or user inactive (many other cases depend on Auth method used) | 授权验证失败。
NotAuthenticated | 401 | View has permission policy that requires authentication | 请登录后重试。
PermissionDenied | 403 | View/object requires permission, user doesn't have one | 无访问权限。
MethodNotAllowed | 405 | View has restriction what HTTP methods can be used | 请求方法无效。
NotAcceptable | 406 | Check the acceptable media types (Accept header) | 请求的数据类型无效。
Gone | 410 | The requested resource is no longer available | -
UnsupportedMediaType | 415 | request data can't be parsed due to invalid media type | 不支持的数据类型。
Throttled | 429 | View has throttle policy and user exceeded the limit | 访问人数过多，请稍后再试。

Our custom exceptions:

| Exception | HTTP Code | Description | Message                           |
|-----------|-----------|-------------|-----------------------------------|
LiveDataError | 500 | Something wrong with getting live prices | 无法获取实时数据。
LiveDataExpired | 410 | Live data expired, need to perform new VT requests | -
GradeNotAvailable | 410 | Grade is not available for new amount of passengers | -
VendorInternalServerError | 500 | Vendor server fails with HTTP Error 500 | 外部数据错误。
VendorInvalidResponseError | 500 | Invalid response from the vendor API |
VendorUnavailableError | 500 | Couldn't connect to the vendor API | 网络异常，请稍后重试。
VendorTimeoutError | 500 | Vendor API request timeout | 请求超时，请稍后重试。
AjaxRequiredError | 400 | View has restriction, request must be XHR | 请使用XHR请求。

Additional info to read:
* http://www.django-rest-framework.org/api-guide/exceptions/