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
* TBD...


# Third-party plugins

* Currently we are using Bootstrap 2.3.2(http://getbootstrap.com/2.3.2) as our basic css framework, while for agency site, we use Bootstrap 3.
* We are using font-awesome as our basic icon library(current version is 4.1.0), generally our UI/UX will give priority to it in design, for those icons that not exist in font-awesome lib, we will generate our own web-font through fontello service, besides, since Bootstrap has it's own icon module, some old part of our site are still using it, we should always consider migrating those icons into font-awesome when we are redesigning those parts since font-awesome is more flexible and scaleable.


# The releationship between our css and less


# LESS Code Structure

* add lang-xx class to body element for identifying language in css


# JS Code Structure


# Django Templates Structure (HTML)

* our templates follow the standard Django template extending mechanism, all templates should extend the `base.html` template.
* our template framework composed by 3 basic parts, the header, the content section and the footer.
* for the content section, it's a two column layout, left for sidebar and right for main content. 
* typically way to compose a new page is to override the "content" block extended from `base.html`.