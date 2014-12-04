# Django Templates Structure (HTML)

* Our django templates located in `youlun/cruise2/templates`.

* Our templates follow the standard Django template extending mechanism, all templates should extend the `base.html` template.

* Our template framework composed by 3 basic parts, the header, the content section and the footer.

* For the content section, it's a two column layout, left for sidebar and right for main content. 

* Typically way to create a new page is to override the "content" block extended from `base.html`.

* When creating a new page, make sure following two block are declared:
    
        {% block body_id %}youlun-homepage{% endblock %}
        {% block body_class %}youlun-homepage{% endblock %}

    Here, `body_id` will finally generate a HTML id attr on `<body>` element. It doesn't really need to be `youlun-homepage` literally, replace it to any page name you are going to use with a prefix `youlun-`, the same as `body_class`, their only difference is that we use `id` for referencing a single page, here is the homepage, but we use `body_class` for a series of pages which share the same layout or styles, for example: confirm email page and email confirmed page can be simply share the same `body_class` `youlun-confirm-process`. When you have some requirements that need to modify an existing page without those two blocks declared, declare them first and put the specific styles into it's corresponding LESS file.