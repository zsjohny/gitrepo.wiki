# Background
PyCharm is a great tool and we'd like to leverage all of its power. In this document we describe how to setup youlun project with PyCharm and enable debugging using remote virtualenv from our vagrant box.

# Prerequisites
1. If you don't have your **vagrant environment** already set up, please following [these steps](https://github.com/360youlun/devops/blob/develop/docs/source/vagrant.rst#start-dev-environment-vm).
2. Start your vagrant by doing `yl up` from **devops** folder.
3. Download PyCharm Professional v4.0.1+ from their [download page](https://www.jetbrains.com/pycharm/download/).

# Setup youlun project

### Open Project
* File > Open ... > Browse for **youlun** folder.

### Configuring Django Support
* File > Settings/Preferences > Languages & Frameworks > Django.
* Check *Enable Django Support*.
* Django project root: Browse and select your `youlun` folder.
* Settings: `cruise2/settings/common.py`
* Manage script: `manage.py`
* Click OK.

### Configuring Remote Interpreter
* File > Settings/Preferences > Project: youlun > Project Interpreter.
* Click the *gear icon* from Project Interpreter (top right) > Add Remote.
* Choose radio button **Vagrant**.
* Vagrant Instance Folder: Browse and select **devops** folder.
* Python Interpreter path: `/home/vagrant/virtualenv/bin/python`
* Click OK.
* You'll be prompted to accept the RSA key from vagrant box. Please accept it.
* You'll notice that PyCharm will upload helpers files to your vagrant. (wait a bit)
* Now the remote virtualenv is proper configured and you can see the versions of every package, similar to how `pip freeze` would show them.
* PyCharm is now recognizing all the packages/libs used in the project.
* Click OK.

### Configuring Django Server Run Target

* Run > Edit Configurations...
* Add new Django Server config by clicking the *top left* plus icon.
* Give it a meaningful name. Let's call it ‘Youlun Django Runserver’.
* Host: `0.0.0.0` - yes it's a wildcard IP.
* Port: `8080`.
* Environment Variables, click `...` button and in that table enter the following:
* `DJANGO_SETTINGS_MODULE` : `cruise2.settings.dev`
* `PYTHONUNBUFFERED` : `1` - this is probably there already.
* Check `Include parent environment variables` checkbox from below, if not already checked.
* Click OK, to set the env vars.
* Python Interpreter should be already set. It's the one you already setup earlier as the remote interpreter.
* Working directory: Browse and choose the **youlun** folder.
* Path mappings, click `...` button and on that table map your absolute path from your **youlun** to the vagrant path `/home/vagrant/workspace/youlun`. Tips: For the first column, just copy the path from previous step.
* Click OK, to set the mapping.
* Click OK, and you are now ready to run/debug it.

Optionally you can also add a Django Runserver bound to the test database: this will help you inspect automated functional tests. To add a new Django Server, just follow the steps from above, but use these:

* Name: `Youlun Django Runserver - Test DB`, or whatever shorter name you prefer.
* Port: `8081`  - use different port to be able to run them both runservers in parallel, if needed.
* Environment Variable: `DJANGO_SETTINGS_MODULE` : `cruise2.settings.ft`

## Run/Debug it

* Go to Run > Run ..., then select `Youlun Django Runserver` or however you named it. This will run the server without debugging capability. It can be accessed at http://yl.dev:8080 or by IP at `192.168.33.20:8080`.
* Similarly go to Run > Debug ..., and run a debugging session for your server. You can test that it works by adding a breakpoint for example inside `applications/web/context_processors.py:web` then refresh home page from http://yl.dev:8080

If everything is well configured you should hit that breakpoint and be able to debug with PyCharm.

Happy debugging!

# Debug Django tests

### Prerequisites
* **Only for Mac users**: Install `xquartz` X11 server to benefit from the X forwarding. Please download and install it from here: http://xquartz.macosforge.org/trac and let the installation to modify your `DISPLAY` env var.

### Environment preparation

* Open a terminal let's have our vagrant box up & running, by executing: `yl up`
* Make sure your `/etc/ssh/ssh_config` on your machine contains the following:
```
ForwardX11Trusted yes
ForwardX11Timeout 1200
```
* Go inside the vagrant box easily by running `yl ssh`
* Make sure inside your vagrant box the `/etc/ssh/ssh_config` contains the following:
```
ForwardX11 yes
ForwardX11Trusted yes
```
* To be sure it's actually in effect run `sudo service ssh restart`
* Close the ssh session with your vagrant. Execute `exit`
* Now let's start a ssh session where X server is forwarded, so that you will be able to see automated tests live on browser. Run `ssh vagrant@127.0.0.1 -p 2222 -X` and as password use `vagrant`.
* `cd ~/workspace/youlun`. Virtualenv inside vagrant box should be already activated. You should see that `(virtualenv)` in front of your shell prompt.

### Test data preparation

* `./manage.py devdata --action prepare_test_db --settings=cruise2.settings.ft` - creates a fresh test DB.
* Add this line: `DJANGO_TEST_SERVER_ADDRESS = "http://192.168.33.20:8081"` in your `cruise2/settings/local.py`. Create the file if you don't have it yet.
* Remember you optionally created a django runserver bound to the test database specified to listen on port `8081`, well now let's Run this server from PyCharm. (that play icon will do it).

### Create a Django test run target

We'd like to create our default configuration, so that when we add new Django test run targets we don't have to configure this over and over again, so to change the default we need to follow these steps:

* Run > Edit Configurations...
* Select Defaults > **Django tests** from the left side and configure it similar to how we did for the [Django server run target](https://github.com/360youlun/youlun/wiki/Setting-up-and-Debugging-with-PyCharm-in-vagrant#configuring-django-server-run-target). 
* We'd like to add some additional *Environment Variable*. Open that table and add the following:

|Name|Value|Description|
|----|-----|-----------|
|REUSE_DB|1|Ensures the existing test database is reused every time.|
|MONITOR|1|Allows FTs to actually open a window of the browser onto your machine|
|DISPLAY|localhost:10.0|Specifies which X display to use|
|DJANGO_SETTINGS_MODULE|cruise2.settings.ft|Use django settings specific for running FTs|

* Click OK, to set these configuration for default Django tests, but stay in *Run/Debug Configurations* window.

Now let's create an actual Django Run Target that can be run/debug within PyCharm.

* Add new Django test config by clicking the *top left* plus icon.
* Give it a meaningful target name to reflect the test suite you want to run. For example let's use "B2C Login Tests"
* Target: `test.ft.b2c.tests_login` - notice this is the path to the test python file, but down below there are a couple of other examples.
* Click OK, to save this Run Target.

NOTE: You'd like to have many Django test run targets for the relevant tests you are interested to debug.

Running/Debugging it is similar to how we did with Django server. However you'll notice in the top right corner there is a dropdown shortcut with run targets. You should have the last created already selected.

Go to `test.ft/b2c/tests_login.py:B2CTestLogin.test_login` and add a breakpoint, now click the *bug* shortcut icon near the run targets dropdown (top right corner).

Other examples of targets that can be used:
* `test.ft.b2c.tests_login:B2CTestLogin.test_login` - to run only the `test_login` method of `py:B2CTestLogin` test class.

That's it you now have a well configured PyCharm - a great tool that visually helps you to debug our project.

# Coming up

* How to actually see the browser in action when tests are running, while still debugging in PyCharm?
* Alternatives to how can we use --pdb CLI debugging.

# Known issues

Some tests are working properly inside vagrant directly, but when ran from PyCharm we get this:

```
Error
Traceback (most recent call last):
  File "/usr/lib/python2.7/unittest/case.py", line 331, in run
    testMethod()
  File "/home/vagrant/workspace/youlun/ft/generic/b2c/tests_generic.py", line 48, in test_destination_detail
    reverse("destinations")
  File "/home/vagrant/virtualenv/local/lib/python2.7/site-packages/selenium/webdriver/remote/webdriver.py", line 185, in get
    self.execute(Command.GET, {'url': url})
  File "/home/vagrant/virtualenv/local/lib/python2.7/site-packages/selenium/webdriver/remote/webdriver.py", line 171, in execute
    response = self.command_executor.execute(driver_command, params)
  File "/home/vagrant/virtualenv/local/lib/python2.7/site-packages/selenium/webdriver/remote/remote_connection.py", line 349, in execute
    return self._request(command_info[0], url, body=data)
  File "/home/vagrant/virtualenv/local/lib/python2.7/site-packages/selenium/webdriver/remote/remote_connection.py", line 379, in _request
    self._conn.request(method, parsed_url.path, body, headers)
  File "/usr/lib/python2.7/httplib.py", line 973, in request
    self._send_request(method, url, body, headers)
  File "/usr/lib/python2.7/httplib.py", line 1007, in _send_request
    self.endheaders(body)
  File "/usr/lib/python2.7/httplib.py", line 969, in endheaders
    self._send_output(message_body)
  File "/usr/lib/python2.7/httplib.py", line 829, in _send_output
    self.send(msg)
  File "/usr/lib/python2.7/httplib.py", line 791, in send
    self.connect()
  File "/usr/lib/python2.7/httplib.py", line 772, in connect
    self.timeout, self.source_address)
  File "/usr/lib/python2.7/socket.py", line 571, in create_connection
    raise err
error: [Errno 111] Connection refused
-------------------- >> begin captured logging << --------------------
pyvirtualdisplay.abstractdisplay: DEBUG: DISPLAY=:0
--------------------- >> end captured logging << ---------------------
```