# Background

In Django business logic and data querying and caching is spread across many places like Forms, Views, Template Tags, Models and so on... It doesn't have a clear separation between Data Access, Data Query, Business logic and presentation so Models and Views are overloaded.

As a consequence when a developer needs to add a piece of logic in the code it's not obvious where it should go and we end up with a lot of inconsistencies and messy code.

So we want to define clear and strict rules and patterns of what type of logic should go where and introduce Services.

More on this on [StackOverflow](http://stackoverflow.com/questions/12578908/separation-of-business-logic-and-data-access-in-django)

# Code Structure and Roles

## Models

Models should be used only for Data Access so no querying the data or Business Logic should be in the models. They should be simple and used as a schema and ORM.

## Services

Services are used to query the data using Models (for MySQL), Cacheback Jobs (for cached ORM queries) or any other storage we're using (Redis, external APIs and so on).
Services are also responsible about caching the data is necessary.
Also if necessary services can call modules responsible for the Business Logic but not have an actual Business Logic code in the service.

The idea behind Services is that we know their API (methods and arguments) and we know exactly what they will return, but the implementation is up to the service and can change in any way without changing the API and affecting other modules using it (ex: switch to another ORM/Storage, add/remove caching, etc).

### Structure of the location of services

Services may have a modular structure of location, i.e. services are grouped together in separate modules, which in turn are grouped in a package named `services` within an application. An example of such structure is a services of the `web` application: https://github.com/360youlun/youlun/tree/develop/applications/web/services

### Adding a new service

If services have a modular structure of location, then it's desirable to share (in the `__init__` file of the ` <app> .services` package) all usable service-classes, for example: https://github.com/360youlun/youlun/blob/develop/applications/web/services/__init__.py . This will allow to access to a service-class without specifying a service-module, for example: `from applications.web.services import BookingService`.

### ModelService

There is a `ModelService` base class implemented to make our generic views more clear.
For now it provides only one method `get_object` to return model instance and can be used in `DetailView`

ModelService source: https://github.com/360youlun/youlun/blob/develop/common/services.py#L52-L77

Example of service:
```python
class PackageService(ModelService):
    """ Service to deal with Package-related data
    """
    class Meta:
        model = Package
        cache_job = cache.PackageDetailJob
```
View example:
```python
class PackageDetailPage(views_base.BaseDetail):
    """
    Package detail view
    """
    model = Package
    template_name = 'packages/package_detail.html'
    context_object_name = 'package'
    service_class = PackageService
    slug_field = 'package_id'
    slug_url_kwarg = 'package_id'
```

TODO We need to refactor other services and views that has similar use-case

## Views, API Serializers, Mixins and Template Tags

These are things that represent the View layer and are working with the request/response and contexts.

They should only process request parameters and call the service and business logic modules to prepare the context.
Just like models they should be as simple as possible.