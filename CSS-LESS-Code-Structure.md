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