# Introduction

* In order to make the most use of css and to reduce the network load of our site accordingly, we decided to wrap some of our custom icons up into a single web-font, in this way we'll have less image requests and more flexibility on dynamically adjusting the icon styles.

# Why another icon font along with font-awesome?

* The answer to this question is straightforward, some icons we are using in our site is not included in font-awesome(or not yet in it's latest version by the time we start implementing our design).

* In most cases, our designer will first look into font-awesome to find an approximate icon, so we don't need to create our own icon.

* For design diversity.

# How to create a custom font

* The actual creating flow is done by our UX designers, including uploading generated font files and it's css demos to our UI repo on github(we are using fontello.com as our font generator).

# How to use the custom font

* For a front-end developer, once finds a new icon that not belongs to either font-awesome or our custom icon font, he should go ask the UX designers for the new icon(most of the time, it'll already be ready for using).

* Our UI repo is separated from youlun repo, so once the UX designers updated the custom font, front-end developers should synchronize the font in youlun repo accordingly, once the new font is ready:

    * Override all the existing fonts under directory `youlun/cruise2/assets/fonts/fontello` using new fonts from `ui/Custom Font/font from custom icon/font`.

    * Update font definition css file `youlun/cruise2/assets/css/icons.css`.

        * Optionally, update font file timestamps query string to force clearing the cached font files.

        * replace the whole `yl-icon-xxx:before` section with the new definitions from `ui/Custom Font/font from custom icon/css/fontello.css`, then add `yl-` prefix back(TODO: generate fonts with `yl-` prefix by default).

    * Be sure not to use `ui/Custom Font/font from custom icon/css/fontello.css` directly because we have made some adjustments to the generated css definitions in case it fits our current design.