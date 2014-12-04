# JS Code Structure

* Our javascript files located in `youlun/cruise2/assets/js`.

* So far, we don't have too much heavy javascript logic in use globally, our custom code mainly located in `site.js`, basically, it is used for some initialization tasks, like the sticky header, responsive tabs, carousel and some Bootstrap scripts like dropdown and tooltips.

# AngularJS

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
                
            * One module only serves one specific component (page or set of pages), "cruiseDetailApp" is used for our [Cruise Detail Page](http://en.ylly.com/cruises/4-nights-bahamas-round-trip-miami-20559/).

        * Controller
        
            * Controllers are declared in "controllers.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/controllers.js` as an example.
            
            * One Angular App may include several more specified logic parts, one controller serves one part.

            * Always break down heavy logic controllers into light ones, so that later they can be easily tested and troubleshooted, for common logic parts, consider converting them into services.

        * Directive

            * Directives are declared in "directives.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/directives.js` as an example.
        
            * We are using directives for scenarios that when we need to dynamically alter one element in the views, like adding events or changing element attributes.

        * Filter

            * Filters are declared in "filters.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/filters.js` as an example.

            * Filters are used to take a set of data as input, apply any filtering logic and return filtered data.

        * Service

            * Services are declared in "services.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/services.js` as an example.

            * We use angular service feature to produce common reusable parts, like helper functions or RESTful API consumers(i.e. Model layer).