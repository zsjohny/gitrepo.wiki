# i18n

* Our site supports multilanguage inherently, current supported languages are `en`(English) and `zh-cn`(Chinese).

* Specific to templates, we use `trans` and `blocktrans` from Django to translate every literal text into current user's language. Basically, all text should be translated if they are translatable.

* Specific to css, we use the `lang-xx` class attached to `<body>` element in LESS to identify the language. here `xx` can be one of the supported languages, and this class can be found in `base.html` template, on `<body>` element.

* Specific to javascript, we have two ways to get current language, one is to query the `lang` attribute attached to the `<html>` root element, the other is to simply detect by something like `$("body").hasClass("lang-xx")`, either is ok, but suggest to use `lang` attr since the `lang-xx` is prepared for LESS.