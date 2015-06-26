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

        When we are using Google Analytics, we'll have to wait for it's main script to be loaded before starting using it, also we can't exactly know when it will finish loading since it loads asynchronously, so if you want to handle tracing job manually, you need to check if `ga` is ready or not.

    * In Baidu Analytics
    
        `_hmt.push(['_trackEvent', Category, Action, Label, Value]);`

        Baidu handle tracing tasks asynchronously inherently, anytime you want to trace some events, just `push` them in to array `_hmt`(already defined as a global variable besides Baidu Analytics code), once itself finished loading, it will handle those events already in the queue automatically.

# Adding Events

* In theory, tracing events can happen on elements which users may trigger event on, like "click", "mouseenter", "hover", "keypress" or any recognizable events, event custom events that can be captured.

* To simplify the procedure of adding tracing events, we wrote a wrapper in `analytics-event-tracking.js` under `youlun/cruise2/assets/js`, once the document is ready, it'll automatically seek for elements with
an attribute named `data-ga-category`, and attach tracing event for it.

    * Attach attribute `data-ga-event` to an DOM element to clarify which DOM event will be involved once a tracing event happened, this is an optional attribute, the default value "click" will be used as the DOM event if not defined.
        
        * If `data-ga-event` got a value of `gaauto`, the wrapper will simply regard it as an tracing event that will be automatically triggered without any user interactions involved. This often happens when the successfully loading of a page needs to be traced as an event.

    * Attach attribute `data-ga-category` to a DOM element to represents for **Category** mentioned above, this is a required attribute.

    * Attach attribute `data-ga-action` to a DOM element to represents for **Action** mentioned above, this is a required attribute.

    * Attach attribute `data-ga-label` to a DOM element to represents for **Label** mentioned above, this is an optional attribute, but better have it.

    * Attach attribute `data-ga-value` to a DOM element to represents for **Value** mentioned above, this is an optional attribute.

    * Special configuration for Baidu

        * Baidu requires the DOM element to have an id defined, for some special elements they might already have ids, but for those ones not have ids, you'll need to add ids for them, to avoid from having a lot of meaningless ids, better follow some regular patterns(it's an optional suggestion). for example:

            `baidu_tracing_LPCPN1` represents for category 'LandingPage' plus action 'Click' plus label 'PageNav1', only use fullname when there are conflicts.

        * Besides adding ids, you also need to go to Baidu Analytics control panel(account already included in passpack), and go to "网站中心(website center)" -> "事件转化目标(target events)" -> "新增事件转化目标(add target events)", from there you can add new target events from the ids aforementioned in two ways:

            * "手动添加": Manually add it through the form baidu provided, you need to provide the ids for the elements to be tracked, also, category, label and action info.

            * "自动添加": Let baidu provide a living preview of the page which you want to add tracking events for, and you can select the elements on that page and add events for them.

    * Finally, for events triggered by user you'll get something like this:

            <input type="Submit" name="submit"
                id="baidu_tracing_LPCSubmit" 
                data-ga-category="LandingPage" 
                data-ga-action="Click" 
                data-ga-label="PageNav2" />

    * But for events that will be automatically triggered, it will become something like this(the element you want to attach tracing event to doesn't matter here, just make sure it's on one DOM element):

            {% block body_attrs %}data-ga-event="gaauto" data-ga-category="SignUpPage" data-ga-action="Register" data-ga-label="Success"{% endblock %}

# Checking Reports

* Go to control panels of both Analytics tool providers to check reports, for Google, check the "Event" channel, for Baidu, check "事件跟踪(event tracing)" channel.