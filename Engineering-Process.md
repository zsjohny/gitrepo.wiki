# Engineering Process

[Old Google Doc](https://docs.google.com/document/d/1GqvCNfQzFKs8eOvcgl9K98_HoWrCT-n4p00RtQDMuNA/edit) (for reference)

## Introduction

We’re using [ScrumBan](http://www.continuousagile.com/unblock/scrumban.html) as our Agile method of choice. 
It’s more like KanBan but with weekly iterations like Scrum and less meetings/process overload.

More info in the Product Management Process document.

## Development Workflow

We’re using [Target Process](https://youlun.tpondemand.com/) to manage all development tasks.

On the Kanban board all the development is happening. 

You can filter it by team, project or even personal.

Generally you can pick any task you think you can do from the top of the backlog and assign to yourself. 
Or ask your team lead to assign tasks. Just try to choose tasks that best suit your skills.

### Priority

"Fix ASAP" bugs always come as highest priority. After that product User Stories and then Engineering stories.

But don't start a new item if you still have anything "In Progress", "Fix Code" or "Fix Bugs".

## Kanban Board

This is the main board where we track all work for all projects, 
there’s also a Personal Kanban view where you can track your own work.

See [[Team Kanban Workflow]]

![Team Kanban Workflow](diagrams/kanban.png)

## Git Workflow

Normally we're using [GitFlow workflow](https://www.atlassian.com/git/workflows#!workflow-gitflow) with [Feature Branches](https://www.atlassian.com/git/workflows#!workflow-feature-branch).

Pull from upstream (develop branch) often to keep it up to date.

### Branch naming

* Feature branches start with “feature/” prefix
* Maintenance branches start with “hotfix/” prefix
* Release branches start with “release/” prefix
* add project code and task/story number to branch name as below:

    - feature/ENG/345-cool-feature
    - hotfix/WEB/444-new-bug
    
### Pull requests

Once your feature is ready for merging into upstream, create a pull-request to develop branch. 
When your feature is merged delete the feature branch from remote.

### Smart Commits

You can (and should) use Target Process git integration in your commit messages to reference the entity (story/task) 
you’re working on and time spent. For example:

`#323 Docstrings fixed time:1 comment:have a look at this refactoring`

## Code Review

We should always review each other’s code, usually within the same team.

When you create a pull-request (PR) provide the TargetProcess (TP) link and a link where your branch can be tested onto your personal staging environment. Then assign it to the appropriate senior:

* Sergey - [light-it](https://github.com/light-it)
* Dmitriy - [magicjohnson](https://github.com/magicjohnson)
* Lucian - [lucianovici](https://github.com/Lucianovici)

Reviewer’s checklist:

* Unit and/or Functional Tests are provided and passes for the new or adjusted code.
* All tests are passing on that branch. We’re using github comment triggers:
 - ok to test
 - ok to FT
 - ok to AT
* Good design (approach, code structure, naming conventions).
* [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself).
* i18n: Any text displayed to the end user must be translated.
* Clean code and meaningful names.
* Verify that functionality and UI/UX are as specified. (onto owner’s personal staging env)

Reviewer will mark PR (set label) after review as:

* ‘reviewed’ if further fixes are needed, (implies adding comments).
* ‘ready to merge’ if everything seems to be OK. 
* Reviewer can also merge PRs, if 100% confident that the code is following the standards mentioned above.

‘reviewed’ PR needs to be handled by the owner and only when all the suggestions and questions are taking into consideration (fixed/answered/clarified) the owner can mark the PR as ‘need review’. After that the reviewer will know to do a final code review.

Even if it’s not ideal the process can be repeated as many times as necessary.

A final review will be performed by our top manager, Evgeny - [littlepea](https://github.com/littlepea), who can filter PRs by ‘ready to merge’ label. Additional comments may be added, but if everything is fine, he will merge it or approve for merging (then you can merge it yourself).

You should merge on GitHub, so if there are conflicts merge develop into your feature branch first, resolve conflicts on your branch and then merge your PR on GitHub. 

If you want a specific person to review your code mention her/him in your PR. For example in DevOps team if Andrii creates a PR he assigns it to the TL but instead of posting in the team channel can just mention Marius:


[add the figure here]


## Code Quality

Our code should follow the standards set by Python and Django community

### PEP8 compliant

To restrict yourself not to commit code that violates PEP8 - install this git pre-commit hook manually or using commands:

```
$ cd <YOULUN_REPO_PATH>
$ s/install_git_hooks.sh
```

[http://legacy.python.org/dev/peps/pep-0008/](http://legacy.python.org/dev/peps/pep-0008/)

Even better is to follow the Google Python Style Guide which has all the rules of PEP-8 and some extra goodies:

[http://google-styleguide.googlecode.com/svn/trunk/pyguide.html](http://google-styleguide.googlecode.com/svn/trunk/pyguide.html)


### Less linter

We integrated **grunt-lesslint** tool to check quality of less files.
Installation steps:

Installation steps:

1. install nodejs (npm)

```
$ brew install node (for OS X users)
$ sudo apt-get install npm (for Ubuntu users)
```
1. install grunt-cli:

```
	$ sudo npm install -g grunt-cli
```

1. install grunt-lesslint and dependencies:

```
	$ cd <youlun repo>
	$ sudo npm install
```


1. run lesslint and you will see report on your screen if everything installed correctly:

```
	$ grunt lesslint
```

### Code Comments

We use RST style comments for all public classes, methods and functions:

[http://www.jetbrains.com/pycharm/webhelp/creating-documentation-comments.html](http://www.jetbrains.com/pycharm/webhelp/creating-documentation-comments.html)
[https://pythonhosted.org/an_example_pypi_project/sphinx.html](http://www.jetbrains.com/pycharm/webhelp/creating-documentation-comments.html)

So this way our code is compatible with Sphinx documentation and IDE integration.
Example:

```python
def public_fn_with_sphinxy_docstring(name, state=None):
    """This function does something.

    :param name: The name to use
    :type name: str
    :param state: Current state to be in
    :type state: bool
    :returns:  the return code
    :rtype: int
    :raises: AttributeError, KeyError

    """
    return 0
```

Generated documentation:

[add the figure here]

Refactoring example:

[https://github.com/360youlun/youlun/commit/35b33da394e2](https://github.com/360youlun/youlun/commit/35b33da394e2)

### Documentation

Every application is delivered with documentation in ideal world. 
To generate documents we use Sphinx-doc in reST format

Here the syntax: 

* https://pythonhosted.org/an_example_pypi_project/sphinx.html
* http://sphinx-doc.org/rest.html

**Note**: if you want to include reference documentation that already exists in docstrings, please read details about **automodule::, autoclass::** directives
All **.rst** files should be created in your package folder (if there is only one doc you can name it README.rst) and then symlinked to
```
    /docs/source/<your_app_name>.rst 
```
or 
```
   /docs/source/<your_app_name>/<your_module_name>.rst 
```
Example: 

```
$ ls -l ./docs/source/apps/
api.rst -> ../../../apps/api/README.rst
excursions.rst -> ../../../apps/excursions/README.rst
```

Example: How to create a symlink:
```
$ mkdir ./docs/source/web
$ cd ./docs/source/web
$ ln -s ../../../web/cache.rst ./
```

**Note**: SourceTree doesn’t see symlinks, if this is your case, it’s easy to version control such files with command line **git** tool

As soon as you created a doc, don’t forget to add it to table of contents (toc) in **index.rst**

And then generate docs using the command below:

```
$ ./manage.py makedoc
```

Docs can be viewed in browser [http://192.168.33.20:8080/docs/index.html](http://192.168.33.20:8080/docs/index.html) or [http://360yln.com/docs/index.html](http://360yln.com/docs/index.html) 

**Note**: you have to be signed into django admin site (as a staff member) for production server.


### Test Coverage
We need to have unit tests for all the classes, methods, functions, etc.

Functional/integrations tests are very appreciated too.

### TDD

Please, use TDD as much as possible. TDD produces simple, testable high quality code that’s easy to maintain.

[http://carljm.github.io/django-testing-slides/](http://carljm.github.io/django-testing-slides/)
[http://www.realpython.com/blog/python/django-1-6-test-driven-development/](http://www.realpython.com/blog/python/django-1-6-test-driven-development/)

#### Unit tests
In each app we prefix test files with test_ and have a separate test file for each python module (except views.py, urls.py, admin.py). For example let’s say we have an app called “agency”:

```
agency
  __init__.py
  admin.py
  forms.py
  models.py
  urls.py
  utils.py
  views.py
  test_forms.py
  test_models.py
  test_utils.py
```

#### Functional / System / Integration tests

These tests should be project-wide and not a part of default test runner.
We keep these under `ft/[app_name]/tests_something.py`

These tests are mainly for views (webtest), AJAX/JS (selenium) and system overall.

We are pre-populating a test database (test_cruise), that is shared across all FTs. See how to handle it here: [http://www.360yln.com/docs/ft.html](http://www.360yln.com/docs/ft.html)

Factory-boy is used to mock objects that we need to add in the test database. All the factories are placed in data/factories. If it makes sense add more data that would be shared across all FTs in `data/factories/data.py`.

DJANGO_TEST_SERVER_ADDRESS setting holds the address that is used to run FTs. Basically we start a new django server (runserver) linked to this pre-populated test database (test_cruise).

Selenium tests are ran headless with firefox! The environment is already available in vagrant dev box. (pyvirtualdisplay using Xvfb with firefox).

Inherit your test class from SimpleTestCase, as much as possible, since we don’t need any DB access, because the server and DB are already set, up & running. Here are typical setUp and tearDown:


