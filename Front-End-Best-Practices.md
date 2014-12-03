# Introduction

* This wiki is dedicated for frontend documentation of `youlun` project, but most of the ideas also can be used in the other projects as well(for example: agency project).


# Development/Testing Checklist

* [Valid HTML5](http://validator.w3.org/)
* [Valid CSS3 / LESS](http://jigsaw.w3.org/css-validator/)
* Follow our [Visual Guideline](https://github.com/360youlun/ui/wiki/Visual-Guideline)
* Run the [Screenshots Tool](http://www.browserstack.com/screenshots/) (access in PassPack)
* Run a performance tool like [WebPageSpeed](http://www.webpagetest.org/)
* [Optimize Images](http://www.smushit.com/ysmush.it/)
* Responsive


# Performance checklist

* [Google Page Speed](https://developers.google.com/speed/pagespeed/) score of 90+
* [Yahoo YSlow](http://yslow.org/) score of 85+
* Optimize HTTP headers
* Optimize images
* Overall page size with images is <1Mb (1.5Mb for Retina)


# Code style

* Use 4 spaces indents (don't use tabs)

* As a convention, we comment a function in javascript like below:

        /**
         * Returns the sum of a and b
         * @param {Number} a
         * @param {Number} b
         * @param {Boolean} retArr If set to true, the function will return an array
         * @returns {Number|Array} Sum of a and b or an array that contains a, b and the sum of a and b.
         */
        function sum(a, b, retArr) {
            if (retArr) {
                return [a, b, a + b];
            }
            return a + b;
        }


# Third-party plugins

* Currently we are using Bootstrap 2.3.2(http://getbootstrap.com/2.3.2) as our basic css framework, while for agency site, we use Bootstrap 3.

* We are using font-awesome as our basic icon library(current version is 4.1.0), generally our UI/UX will give priority to it in design, for those icons that not exist in font-awesome lib, we will generate our own web-font through fontello service, besides, since Bootstrap has it's own icon module, some old part of our site are still using it, we should always consider migrating those icons into font-awesome when we are redesigning those parts since font-awesome is more flexible and scaleable.


# The relationship between our css and less

* Our css files located in `youlun/cruise2/assets/css`.

* In order to improve out css developing flow, we decided to write css in LESS, so, any new styles should be in LESS format, not in raw css.

* We have converted almost all css files into LESS, except for the one `style.css`, since it includes too many rules that can't be converted into LESS correctly, so, for now we use both `style.css` and LESS at the same time.

* Since `style.css` is too bloated, hard to control and some kind of messy, we decided not to touch it, not add any new styles into it but put all of them into LESS, everytime we redesign some parts of our site, we use LESS to override the styles come from `style.css`, in some situation if we are pretty sure we can handle the styles, we can completely remove the old styles from `style.css` and write LESS instead, in this way, piece by piece, until one day we completely remove `style.css` and only have our LESS leave behind.


# LESS Code Structure

* Our less files located in `youlun/cruise2/assets/less`.

* All less files have prefixs for explaining their specific purpose.

* Prefix `youlun-` represents the application entrance, typically all less should be imported into `youlun-base.less`.

* Prefix `page-` represents one or many specific pages.

* Prefix `include-` represents one specific module or any single part to be included.

    * `include-import.less` defines global LESS vars and mixins.

        * Global color and font variables are generated through the `Visual Guideline` [https://github.com/360youlun/ui/wiki/Visual-Guideline](https://github.com/360youlun/ui/wiki/Visual-Guideline), any colors or styles that might be used also in some other parts should be defined as LESS variables, and anytime someone is going to change the styles, please check first if these variables exist or not, confirm with our UX and define new variables if necessary.

        * When we come across with some code pieces that can be reused later during developing, we should always considering creating a LESS mixin for them, for example, the mixin to generate border-radius styles looks like this:

                // box shadow
                .box-shadow (@shadow) {
                    -webkit-box-shadow: @shadow;
                       -moz-box-shadow: @shadow;
                            box-shadow: @shadow;
                }

    * If it represents a module, it's code should be wrapped up using the namespace `.youlun` to restrict it's scope to our `youlun` site(`youlun` also is a class of the `<body>` element).
* Prefix `section-` represents one specific section, generally in this section there can be one or many pages which share some common style rules.

* As we already mentioned in previous section, those styles in `style.css` sometimes will conflict with our new design, then we'll put our custom styles into `include-custom.less` to override the old styles, `include-custom` is dedicated for this kind of siturations, any cohesive code pieces that act like single modules should be placed into more specific LESS files.


# JS Code Structure

* Our javascript files located in `youlun/cruise2/assets/js`.

* So far, we don't have too much heavy javascript logic in use globally, our custom code mainly located in `site.js`, basically, it is used for some initialization tasks, like the sticky header, responsive tabs, carousel and some Bootstrap scripts like dropdown and tooltips.


# Django Templates Structure (HTML)

* Our django templates located in `youlun/cruise2/templates`.

* Our templates follow the standard Django template extending mechanism, all templates should extend the `base.html` template.

* Our template framework composed by 3 basic parts, the header, the content section and the footer.

* For the content section, it's a two column layout, left for sidebar and right for main content. 

* Typically way to create a new page is to override the "content" block extended from `base.html`.

* When creating a new page, make sure following two block are declared:
    
        {% block body_id %}youlun-homepage{% endblock %}
        {% block body_class %}youlun-homepage{% endblock %}

    Here, `body_id` will finally generate a HTML id attr on `<body>` element. It doesn't really need to be `youlun-homepage` literally, replace it to any page name you are going to use with a prefix `youlun-`, the same as `body_class`, their only difference is that we use `id` for referencing a single page, here is the homepage, but we use `body_class` for a series of pages which share the same layout or styles, for example: confirm email page and email confirmed page can be simply share the same `body_class` `youlun-confirm-process`. When you have some requirements that need to modify an existing page without those two blocks declared, declare them first and put the specific styles into it's corresponding LESS file.


# i18n

* Our site supports multilanguage inherently, current supported languages are `en`(English) and `zh-cn`(Chinese).

* Specific to templates, we use `trans` and `blocktrans` from Django to translate every literal text into current user's language. Basically, all text should be translated if they are translatable.

* Specific to css, we use the `lang-xx` class attached to `<body>` element in LESS to identify the language. here `xx` can be one of the supported languages, and this class can be found in `base.html` template, on `<body>` element.

* Specific to javascript, we have two ways to get current language, one is to query the `lang` attribute attached to the `<html>` root element, the other is to simply detect by something like `$("body").hasClass("lang-xx")`, either is ok, but suggest to use `lang` attr since the `lang-xx` is prepared for LESS.


# Backward Compatibility

* Our site support IE8+, firefox and webkit based browsers like chrome and safari.


# Angular Part

* Background

    * In order to meet our growing front-end business logic, we decided to start using a front-end MVC framework, thus we can focus on our business logic rather than the integration process of RESTful API consumer engine and front-end template engine and other stuffs.

* We are using AngularJS as our front-end MVC framework because it has a prosperous community and relatively easier to find answers and solutions.

* We are using AngularJS 1.3.0. Like what the other front-end MVC frameworks do, Angular changes day by day, we need to keep in mind not to mix the versions up when finding solutions on the internet.

* We are using Angular like below:

    * Separate different business features into different "module"s, or APPs.

    * Integrate angular APPs with Django and let them communicate between each other.

    * Share the same logic between B2B and B2C projects(that is, apply one angular APP to both B2B and B2C projects, so be careful when changing critical logic parts).

* How do we organize our angular APPs?

    * Currently we have one relatively stable APP - "cruiseDetailApp" and one on-going APP for our new PMS feature.

    * Follow the common community conventions and separate angular files into specific parts:

        * Module(APP)
            
            * Module is declared in "module.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/module.js` as an example.
                
            * One module only serves one specific business feature, "cruiseDetailApp" is used for our live pricing feature(TP: #2039).

        * Controller
        
            * Controllers are declared in "controllers.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/controllers.js` as an example.
            
            * One business feature may include several more specified logic parts, one controller serves one part.

            * Always break down heavy logic controllers into light ones, so that later they can be easily tested and troubleshooted, for common logic parts, consider converting them into services.

        * Directive

            * Directives are declared in "directives.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/directives.js` as an example.
        
            * We are using directives for scenarios that when we need to dynamically alter one element in the views, like adding events or changing element attributes.

        * Filter

            * Filters are declared in "filters.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/filters.js` as an example.

        * Service

            * Services are declared in "services.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/services.js` as an example.

            * We use angular service feature to produce common reusable parts, like helper functions or RESTful API consumers(i.e. Model layer).


# Functional Tests

* Functional tests here means the tests in python format which are created by backend developers.

* Functional tests will test the items based on our acceptance criteria in the project management system(TP now).

* Frontend developers don't need to write functional tests currently, but they need to maintain them to keep them up-to-date with the latest frontend changes(often only html structure changes).

* To run functional tests on your local dev, ssh into vagrant, enter "cruisedev" dir, then follow these steps:
    * `rm data/sql/test.dump`
    * `./run_tests.sh`

    If everything is ok, the output message will be kind of like this:

        DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:1069
        ...DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:0
        DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:1095
        ..DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:0
        .....DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:1090
        ..DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:0
        DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:1054
        ....DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:0

        ----------------------------------------------------------------------
        Ran 71 tests in 386.187s

        OK
        Server killed
        (virtualenv)vagrant@vagrant-ubuntu-trusty-64:~/cruisedev$

    Otherwise, you need to check the error message and try to find out why it failed, you might need backend developers' help here.

* Frontend developers should always consider not to break the already existing backend functional tests, after one feature(or hotfix, etc.) has been finished developing, try to run tests on your local dev environment and make sure the tests are not affected by the changes to the html structure, try to fix them if they are failed, ask the test author for help if necessary.