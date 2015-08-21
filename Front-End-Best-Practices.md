# Introduction

* This wiki is dedicated for frontend documentation of `youlun` project, but most of the ideas also can be used in the other projects as well(for example: agency project).


# Development/Testing Checklist

* [Valid HTML5](http://validator.w3.org/)
* [Valid CSS3 / LESS](http://jigsaw.w3.org/css-validator/)
* Follow our [Visual Guideline](https://github.com/360youlun/ui/wiki/Visual-Guideline)
* [Follow HTML/CSS best practice](http://codeguide.co/)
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

# Backward Compatibility

* Our site support IE9+, firefox and webkit based browsers like chrome and safari.