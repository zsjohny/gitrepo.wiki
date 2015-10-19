# Background

Non-Functional requirements are the standards that apply to every feature/story that don't need to be explicitly specified as Product requirements but should still be followed and respected by developers and tested by QA.




# DEV Specific 

## Code quality

Any code that gets merged into the mainline (develop) should pass the following checks:

* Code peer-reviewed (see [Code Review](https://github.com/360youlun/youlun/wiki/Engineering-Process#code-review))
* New code is covered by automated tests (and they pass)
* No conscious technical debt added
* [Clean Code](https://cleancoders.com/) rules followed
* Our internal [Back-End](https://github.com/360youlun/youlun/wiki/Service-Layer-and-Back-end-Code-Architecture) and [Front-End](https://github.com/360youlun/youlun/wiki#front-end) standards followed
* Passes [static code analysis](https://github.com/360youlun/youlun/wiki/Engineering-Process#code-quality) tools like PEP8, Pylint, LessLint, JSLint
* [Documented](https://github.com/360youlun/youlun/wiki/Engineering-Process#documentation)

## Performance

TBD: Performance requirements strongly depend on SLA (see above)

But as a general rule it's safe to say that for Back-End any GET requests should be served under 1000ms, and anything over 2000ms should be unacceptable.

For Front-End we should keep page size under 1Mb and not allow pages heavier than 2Mb and generally follow the standards of:

* Google PageSpeed
* YSlow
* Sitespeed.io

### Exceptions

Following products don't require specific Performance testing:

* Django Admin
* ERP (Internal tools)
* ABE (Agents Booking Engine)

## Test coverage

See [Test Coverage](https://github.com/360youlun/youlun/wiki/Engineering-Process#test-coverage)...

In general we don't have a fixed number for test coverage because it's not a straight-forward metric to use and can be dangerous.
But we should still keep the overall codebase "Line Coverage" over 70% and target towards 85%+, and for new code we should keep it at 85%+ all the time.

You can see the current test coverage trend in CI: [Unit Tests (develop)](http://ci.ylly.co/view/build/job/origin-develop-unit-tests/)

### Exceptions

Following products don't require Functional and Acceptance tests (but still need Unit tests):

* Django Admin
* ERP (Internal tools)

# DevOps Specific

## Security

* No passwords or secure credentials should be saved together with the code (ex: Django Settings)
* Communication with database only allowed via ORM (to prevent SQL injection)
* User-input should be always validated
* Web forms should be protected by tools like CSRF, Honeypot, CAPTCHA

# QA Specific 

## External quality

TBD...

## SLA 

TBD...

## Browser compatibility

See WEB Application [Compatibility Testing](https://github.com/360youlun/qa/wiki/QA-Working-Process#5-compatibility-testing)

![Compatibility testing ](http://a2.qpic.cn/psb?/V11RBI7f3wx65q/efY.M2sUdNdafZhArV8YUZDlZb6qRT7VKOCaX18oSU8!/b/dHUBAAAAAAAA&bo=MAXaAQAAAAADAMs!&rf=viewer_4&t=5)