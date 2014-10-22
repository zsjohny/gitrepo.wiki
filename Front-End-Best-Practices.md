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

* Our css files located in `youlun/cruise2/assets/css`
* In order to improve out css developing flow, we decided to write css in LESS, so, any new styles should be in LESS format, not in raw css.
* We have converted almost all css files into LESS, except for the one `style.css`, since it includes too many rules that can't be converted into LESS correctly, so, for now we use both `style.css` and LESS at the same time.
* Since `style.css` is too bloated, hard to control and some kind of messy, we decided not to touch it, not add any new styles into it but put all of them into LESS, everytime we redesign some parts of our site, we use LESS to override the styles come from `style.css`, in some situation if we are pretty sure we can handle the styles, we can completely remove the old styles from `style.css` and write LESS instead, in this way, piece by piece, until one day we completely remove `style.css` and only have our LESS leave behind.


# LESS Code Structure

* Our less files located in `youlun/cruise2/assets/less`.
* All less files have prefixs for explaining their specific purpose.
* Prefix `youlun-` represents the application entrance, typically all less should be imported into `youlun-base.less`.
* Prefix `page-` represents one or many specific pages.
* Prefix `include-` represents one specific module or any single part to be included. While `include-import.less` defines global LESS vars and mixins.
* Prefix `section-` represents one specific section, generally in this section there can be one or many pages which share some common style rules.
* Add lang-xx class to body element for identifying language in css.


# JS Code Structure


# Django Templates Structure (HTML)

* our templates follow the standard Django template extending mechanism, all templates should extend the `base.html` template.
* our template framework composed by 3 basic parts, the header, the content section and the footer.
* for the content section, it's a two column layout, left for sidebar and right for main content. 
* typically way to compose a new page is to override the "content" block extended from `base.html`.