# Background
We decided to use Jasmine 2.0.0 so that we can test the business logic implemented client side only.
To be able to generate jUnit xml reports we are using [grunt-contrib-jasmine](https://github.com/gruntjs/grunt-contrib-jasmine)

### How it works?

Run `./run_jasmine.sh`

1. it is computing the spec runner html on the fly based on the `Gruntfile` configuration.
2. it runs the spec runner with PhantomJS, in headless mode.
3. it generates the xml reports in `reports/jasmine_report/` that are consumed by jenkins.

# Code structure

So far there is support only for testing angular applications, but we should be looking forward to provide ways to test the rest of the business logic implemented client side.

All angular applications must follow these conventions:

* They are placed in `assets/js/angular/*` folders. Note that each django application has its own `assets` folder.
* They have their own folder suffixed with `App`, e.g. `assets/js/angular/baseApp/` or `assets/js/angular/cruiseDetailApp/`
* Their folders are camelCase.
* Inside their folders they should contain the following files, even if they are empty: module.js, directives.js, controllers.js, services.js and filters.js.
* Each angular app must have a `spec/` folder inside, where there are one or more jasmine spec files.
* Each spec file is suffixed with `Spec`, e.g. `bookingPassengersApp.js`

Example:
```
├── baseApp
│   ├── controllers.js
│   ├── directives.js
│   ├── filters.js
│   ├── module.js
│   ├── services.js
│   └── spec
│       └── baseAppSpec.js
├── bookingPassengersApp
│   ├── controllers.js
│   ├── directives.js
│   ├── module.js
│   ├── services.js
│   └── spec
│       └── bookingPassengersAppSpec.js
├── bookingPriceBreakdownApp
│   ├── controllers.js
│   ├── directives.js
│   ├── module.js
│   ├── services.js
│   └── spec
│       └── bookingPriceBreakdownAppSpec.js
```

# Unit Tests

We should implement our code in such a way that it is easy to test it as individual decoupled units, i.e. the unit test concept.

Please follow [jasmine tutorial](http://jasmine.github.io/2.0/introduction.html) to understand how we can create specs or test cases with jasmine.

Also read important related topics from [angular docs](https://docs.angularjs.org/guide/unit-testing) such as separation of concerns.

So, in general, if we develop taking into consideration that we need to unit test the code we write, usually we're going to be just fine. However TDD approach is the intended way to go.

# Tips

Let's collect a bunch of tips and best practice we find as we experience with this so that we are all on the same page.

* Do separate the DOM manipulation from any other business logic.
* Write unit tests not functional tests, we're using selenium for functional tests.
* Our code won't have big functions (more than 10-15 lines) Instead we should split them.
* Our functions _should_ have as less arguments as possible, so that they can be easily tested.
* ... to be added more.