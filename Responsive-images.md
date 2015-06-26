## Overview

We use [Imgix](http://www.imgix.com/) for making images responsive. It's usage is slightly different from what can be seen in the examples due to the plugin's inability to process hidden images correctly.

In order to make images responsive it's necessary to add a specific class to the element in question, regardless if it's a `div` or a `img`, depending on what you use it for:
* **imgix-fluid-able** for images that have set height and width;
* **imgix-long-fluid-able** for images that only require width but may have varying height.

The class set will mark that element for responsive fetching, and prevent the image to be requested later, after the first time. This will prevent duplication of resources and maintain a low website size.

When we run `Youlun.imageSizeHandler.parseVisibleImgix()` we search for all visible images with a `imgix...able` and adds a new class `imgix...visible`. When this is done the element in question gets a `has-image=true` attribute to mark it so we don't fetch for that element later.

We should take in to consideration the time at which the content is loaded. If an image type element (`div` or `img`) is added to the DOM later than run-time, or an images is not shown at run-time we should call `Youlun.imageSizeHandler.parseVisibleImgix()` whenever we need to show a new element(for example when we switch tabs). 

At this moment we are not supporting ad-hoc variations in size of a currently loaded image

## How to use

1. Add one of the two classes to the element you want to be responsive `imgix-fluid-able` `imgix-long-fluid-able`
2. Add `data-src` attribute with the original url of the image. We should remove `src` tags and background images in order to prevent duplicat fetches for the same image.
3. Call `Youlun.imageSizeHandler.parseVisibleImgix()` when the image should be shown. This does not have to be done for images that are visible and and added before DOM ready.

## Testing on staging and local

In order to preview images on staging and local one must first add the `ENG_FORCE_HTTP_FALLBACK_DOMAIN` waffle switch. Upon setting the switch to `on` the user will be able to see media images in imgix placeholders. The side-effect of activating the switch is that localy uploaded media images won't work.
