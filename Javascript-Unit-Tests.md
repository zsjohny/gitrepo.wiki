# Background
We decided to use Jasmine 2.0.0 so that we can test the business logic implemented client side only.
To be able to generate jUnit xml reports we are using [grunt-contrib-jasmine](https://github.com/gruntjs/grunt-contrib-jasmine)

### How it works?

Run `./run_jasmine.sh`

1. it is computing the spec runner html on the fly based on the `Gruntfile` configuration.
2. it runs the spec runner with PhantomJS, in headless mode.
3. it generates the xml reports in `reports/jasmine_report/` that are consumed by jenkins.

# Code structure

# Angular Unit Tests

# Advices
