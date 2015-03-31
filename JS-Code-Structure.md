# JS Code Structure

* Our javascript files located in `youlun/cruise2/assets/js`.

* So far, we don't have too much heavy javascript logic in use globally, our custom code mainly located in `site.js`, basically, it is used for some initialization tasks, like the sticky header, responsive tabs, carousel and some Bootstrap scripts like dropdown and tooltips.

## Structure convention
We should have all JS files split into the following categories:
* Core JS files `<!-- Core JS files -->`
* Section JS files `<!-- Section JS files -->`
* Page specific
    * Page specific Core AngularJS files `<!-- Page specific Core AngularJS files -->`
    * Page specific AngularJS files `<!-- Page specific AngularJS files -->`
    * Page specific JS files `<!-- Page specific JS files -->`
* External / Analytics JS files `<!-- External / Analytics JS files -->`
* Sekizai Django CMS JS plugins `<!-- Sekizai Django CMS plugins -->`

Each of the above categories should have its JS files compressed into a single one, so we'll have at most 7 compressed JS files on a page, at a time.

All files included in the above categories should be compressed (added between `{% compress js %}` blocks).
Before starting to render the compressed blocks, we should have an HTML comment (the ones from the right hand side of the list items above) telling  us which is the category that comprises the JS files that are about to be included.

Example:

    <!-- Page specific Core AngularJS files -->
    {% compress js %}
        <script src="{{ STATIC_URL }}js/angular/1.3.0/angular.min.js"></script>
        <script src="{{ STATIC_URL }}js/angular/1.3.0/angular-resource.min.js"></script>
    {% endcompress %}`

# AngularJS

* Background

    * In order to meet our growing front-end business logic, we decided to start using a front-end MVC framework, thus we can focus on our business logic rather than the integration process of RESTful API consumer engine and front-end template engine and other stuffs.

* We are using AngularJS as our front-end MVC framework because it has a prosperous community and relatively easier to find answers and solutions.

* We are using AngularJS 1.3.0. Like what the other front-end MVC frameworks do, Angular changes day by day, we need to keep in mind not to mix the versions up when finding solutions on the internet.

* We are using Angular like below:

    * Separate different business features into different "module"s, or APPs.

    * Integrate angular APPs with Django and let them communicate between each other.

    * Share the same logic between B2B and B2C projects(that is, apply one angular APP to both B2B and B2C projects, so be careful when changing critical logic parts, while something need to be pointed out here is that B2B and B2C have different views since they have different UI; for controllers and models, things are seldomly changed).

* How do we organize our angular APPs?

    * Build a global APP(for now is baseApp) that holds the critical logic parts which will be applied across the whole site, and all other APPs should all be extended from this APP to obtain those common functional parts.

    * Follow the common community conventions and separate angular files into specific parts:

        * Module(APP)
            
            * Module is declared in "module.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/module.js` as an example, as a convention, it should be extended from `baseApp`.
                
            * One module only serves one specific component (page or set of pages), "cruiseDetailApp" is used for our [Cruise Detail Page](http://en.ylly.com/cruises/4-nights-bahamas-round-trip-miami-20559/).

        * Controller
        
            * Controllers are declared in "controllers.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/controllers.js` as an example.
            
            * One Angular App may include several more specified logic parts, one controller serves one part.

            * Always break down heavy logic controllers into light ones, so that later they can be easily tested and troubleshooted, for common logic parts, consider converting them into services.

        * Directive

            * Directives are declared in "directives.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/directives.js` as an example, those common directives should be subject to `baseApp` module.
        
            * We are using directives for scenarios that when we need to dynamically alter one element in the views, like adding events or changing element attributes.

        * Filter

            * Filters are declared in "filters.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/filters.js` as an example, those common filters should be subject to `baseApp` module.

            * Filters are used to take a set of data as input, apply any filtering logic and return filtered data, but will not change the original set of data.

        * Service

            * Services are declared in "services.js", take `youlun/cruise2/assets/js/angular/cruiseDetailApp/services.js` as an example, those common services should be subject to `baseApp` module.

            * We use angular service feature to produce common reusable parts, like helper functions or RESTful API consumers(i.e. Model layer).

* Backend Restful API mock

   * The backend restful mocking is implemented by decorating the Angular built in $resource service. That means that this mocking implementation will only works for restful API invocation via $resource created objects. The implementation of the $resource service decorating resides in the script file `cruise2/assets/js/angular/middlewares/appResoureoverride.js`. To enable mock up in your Angular app, include this script after your Angular module declaration. And the script reference should be placed inside of a Django template block `{% if REST_API_MOCK %} {% endif %}`, which make the mocking be enabled only when the page that contains the script reference accessed with a query parameter `api_mock` set to positive values, such as `mock_api=1`.

   * The mocking implementation needs to be told which backend api to mock and how. This is achieved by registering a specific Angular constant object. The name of the constant is formed by prefix the name of the backend api with `__backend_api_mock__`.  The constant object is an plain javascript object which contains the following attributes:

    - url: The pattern name of the backend rest api. The pattern name is the key of a mapping that match a user friendly name to a backend url.

    - overrides: The overrides property's value is a array of object that contains a couple of attributes 'method' and 'result'. The method property is the resource action method to override. The result property is value to be returned from the override method.

   * The convention is to place the mocking definition for each backend in an separate script file. The script is named after the pattern name. And these mocking definition script files go into the folder `cruise2/assets/js/angular/mocks`. There is a sample mock definition script under this folder named `ship-by-cruise-line-list.js` for your reference.  
 
   * Generally, the actions to take to create a backend api mock are:

       - Define the backend definition.
       
       - Reference the backend definition and mock implementation scripts into your Angular App, in an Django conditional block.
       
       - Visit the page which contains the the mock references with query string parameter `mock_api=1` to see it in action.  