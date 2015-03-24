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

| Exception | HTTP Code | Description | English Message                      |Chinese Message
|-----------|-----------|-------------|--------------------------------------|-------------------------------|
APIException | 500 | Something wrong with a server | Something wrong with our server, please retry  | 服务器错误，请稍后再试。
Http404 | 404 | Object does not exist (detail view) | The content you requested does not exist | 您请求的内容并不存在。
ParseError | 400 | Request data can't be parsed (i.e json) | Sorry, we got a problem while loading data. Please try again later | 数据错误，请稍后重试。
AuthenticationFailed | 401 | Invalid login/password, token or user inactive (many other cases depend on Auth method used) | Sorry, we got a problem while loading data. Please try again later |登录失败，请检查您填写的信息是否正确。
NotAuthenticated | 401 | View has permission policy that requires authentication | Sorry, we got a problem while loading data. Please try again later | 请登录后重试。
PermissionDenied | 403 | View/object requires permission, user doesn't have one | Sorry, we got a problem while loading data. Please try again later | 无访问权限。
MethodNotAllowed | 405 | View has restriction what HTTP methods can be used | Sorry, we got a problem while loading data. Please try again later | 请求方法无效。
NotAcceptable | 406 | Check the acceptable media types (Accept header) | Sorry, we got a problem while loading data. Please try again later | 请求的数据类型无效。
Gone | 410 | The requested resource is no longer available | Sorry, we got a problem while loading data. Please try again later | 请求的数据不存在。
UnsupportedMediaType | 415 | request data can't be parsed due to invalid media type | Sorry, we got a problem while loading data. Please try again later | 不支持的数据类型。
Throttled | 429 | View has throttle policy and user exceeded the limit | User Request exceeds limitation   | 访问人数过多，请稍后再试。

Our custom exceptions:

| Exception | HTTP Code | Description | English Message                      |Chinese Message
|-----------|-----------|-------------|-----------------------------------|------------|
LiveDataError | 500 | Something wrong with getting live prices | Data Connection Error | 无法获取实时数据。
LiveDataExpired | 410 | Live data expired, need to perform new VT requests | Data Connection Error| 实时数据已失效。
GradeNotAvailable | 410 | Grade is not available for new amount of passengers |Data Connection Error| 实时数据已失效。
VendorInternalServerError | 500 | Vendor server fails with HTTP Error 500 |Data Connection Error| 外部数据错误。
VendorInvalidResponseError | 500 | Invalid response from the vendor API |Data Connection Error| 外部数据错误。
VendorUnavailableError | 500 | Couldn't connect to the vendor API | Data Connection Error|网络异常，请稍后重试。
VendorTimeoutError | 500 | Vendor API request timeout | Data Connection Error|请求超时，请稍后重试。
AjaxRequiredError | 400 | View has restriction, request must be XHR | Data Connection Error|请使用XHR请求。
NoAdultPassengers | 400 | There is no a single adult in passenger list | At least one passenger is required | 请至少添加一名乘客。

Additional info to read:
* http://www.django-rest-framework.org/api-guide/exceptions/