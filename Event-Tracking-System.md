# Introduction

* In order to help production and marking departments make better decisions, we decided to track user events on b2c site using third-party services Google Analytics and Baidu Analytics(a chinese domestic analytics service provider, works almost the same way like Google Analytics).

# How It Works?

* Each event we are going to track has four important attributes(these definitions are taken directly from Google Analytics):

    * **Category (required)**: The category is at the top of the hierarchy. It’s a way to bundle user activity together. "Slideshow", "Videos", and "Downloads" are good examples of categories, though you can be as specific or broad as your content requires. 

    * **Action (required)**: The action is literally what the user does. For a video player example, potential actions might be: play, pause, share, get embed link, etc. 

    * **Label** (optional): Provides a bit more information about the user's action. For example, if you are using events to track a video player you might record the movie name as the label when an action occurs. That provides more context to what the user is doing. 

    * **Value** (optional): Any positive integer value. It’s a number. You can use it to count things, like dollars or seconds. If you choose to use your event as a goal, then you can specify that Google Analytics use the event value as the goal value. 

* Tracking events rely on DOM events, since they are both talking about user actions, but DOM events fired doesn't mean tracking events are also fired, you need to fire them manually in your DOM event handles.

* Based on the current analytics tool versions we are using now, using syntax like below to fire tracking events.

    * In Google Analytics

        `ga("send", "event", Category, Action, Label, Value);`, as we already mentioned, Label and Value are optional, in our landing page, we used Label, but no Value.

        When we are using Google Analytics, we'll have to wait for it's main script to be loaded before starting using it, also we can't exactly know when it will finish loading since it loads asynchonously, so if you want to handle tracing job manually, you need to check if `ga` is ready or not.

    * In Baidu Analytics
    
        `_hmt.push(['_trackEvent', Category, Action, Label, Value]);`

        Baidu handle tracing tasks asynchonously inherently, anytime you want to trace some events, just `push` them in to array `_hmt`(already defined as a global variable besides Baidu Analytics code), once itself finished loading, it will handle those events already in the queue automatically.

# Adding Events

* To simplify the procedure of adding tracing events, we wrote a wrapper in `analytics-event-tracking.js` under `youlun/cruise2/assets/js`, once the document is ready, it'll automatically seek for elements with
an attribute named `data-ga-category`, and attach tracing event for it.

    * 

# Checking Reports 