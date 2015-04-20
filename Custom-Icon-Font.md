# Introduction

* In order to make the most use of css and to reduce the network load of our site accordingly, we decided to wrap some of our custom icons up into a single web-font, in this way we'll have less image requests and more flexibility on dynamically adjusting the icon styles.

# Why another icon font along with font-awesome?

* The answer to this question is straightforward, some icons we are using in our site is not included in font-awesome(or not yet in it's latest version by the time we start implementing our design).

* In most cases, our designer will first look into font-awesome to find an approximate icon, so we don't need to create our own icon.

* For design diversity.

# How to add icons into the custom icon font

* Before, UX designers took care of the creating flow, now front-end developers are in charge of that, including uploading generated font files and it's css demos to our UI repo on github(we are using [fontello.com](http://fontello.com) as our font generator). The actual creating flow will be:

    * Ask UI or UX for the new icon that you want to use, and they'll give you a svg icon.
    
    * Check in the given svg icon into our [svg icons directory in UI repo](https://github.com/360youlun/ui/tree/master/Custom%20Font/svg) and push to github.

    * Go to [fontello.com](http://fontello.com), upload all the svg icons inside the aforementioned directory.

    * Don't modify any attributes, but besure to add a `yl-icon-` prefix, in the settings panel.

    * Click "Download Webfont".

    * Update the old font files inside [font from custom icon](https://github.com/360youlun/ui/tree/master/Custom%20Font/font%20from%20custom%20icon) using the downloaded font files and push to github.

* Our custom icon font will always have `yl-icon-` prefix, just like font-awesome has `fa-` prefix.

* Notice that till now the font can't be updated gradually, everytime we modify some icons(include adding/updating/removing), we must generate the font again.

# How to use the custom icon font

* For a front-end developer, once finds a new icon that not belongs to either font-awesome or our custom icon font, he should go ask the UX designers for the new icon(most of the time, it'll already be ready for using).

* Our UI repo is separated from youlun repo, so once the custom font gets updated, front-end developers should synchronize the font in youlun repo accordingly, follow this:

    * Override all the existing fonts in directory [youlun/cruise2/assets/fonts/fontello](https://github.com/360youlun/youlun/tree/develop/cruise2/assets/fonts/fontello) using new fonts from [ui/Custom Font/font from custom icon/font](https://github.com/360youlun/ui/tree/master/Custom%20Font/font%20from%20custom%20icon/font).

    * Update font definition css file [youlun/cruise2/assets/css/icons.css](https://github.com/360youlun/youlun/blob/develop/cruise2/assets/css/icons.css).

        * Front-end developer must update the trailing hash string of the basename of the font file(e.g. `-78739408` in `fontello-78739408.eot`) for cache bursting in CDN network, timestamp query string is not reliable(TODO: introduce front-end automating build tools like gulp to handle this task).

        * replace the whole `yl-icon-xxx:before` section with the new definitions from [ui/Custom Font/font from custom icon/css/fontello.css](https://github.com/360youlun/ui/blob/master/Custom%20Font/font%20from%20custom%20icon/css/fontello.css).

    * Be sure not to use `ui/Custom Font/font from custom icon/css/fontello.css` directly because we have made some adjustments to the generated css definitions in case it fits our current design.

* To use an icon in template, follow the similiar syntax based on font-awesome:

        <i class="yl-icon-xxx"></i>

    No need to add a general icon class like `fa` in font-awesome here.