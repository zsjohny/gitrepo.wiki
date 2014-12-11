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

### Configuring Django Server Run Target

* Run > Edit Configurations...
* Add new Django Server config by clicking the *top left* plus icon.
* Give it whatever name you’d like. Let's call it ‘Youlun Debug Server’.
* Host: `0.0.0.0` - yes it's a wildcard IP.
* Port: `8888`.
* Environment Variables, click `...` button and in that table enter the following:
* `DJANGO_SETTINGS_MODULE` : `cruise2.settings.dev`
* `PYTHONUNBUFFERED` : `1` - this is probably there already.
* Check `Include parent environment variables` checkbox from below, if not already checked.
* Click OK, to set the env vars.
* Python Interpreter should be already set. It's the one you already setup earlier as remote interpreter.
* Working directory (Optional): Browse and choose the **youlun** folder.
* Path mappings, click `...` button and on that table map your absolute path to your **youlun** folder with vagrant's workspace like this `[absoulte-path]/youlun` : `/home/vagrant/workspace/youlun`
* Click OK, to set the mapping.
* Click OK, and you are now ready to run/debug it.

## Run/Debug it

* Go to Run > Run ..., then select `Youlun Debug Server` or whatever you named it. This will run the server without debugging capability. It can be accessed at http://yl.dev:8888 or by IP at `192.168.33.20:8888`.
* Similarly go to Run > Debug ..., and run a debugging session for your server. You can test that it works by adding a breakpoint for example inside `applications/web/context_processors.py:web` then refresh home page from http://yl.dev:8888

If everything is well configured you should hit that breakpoint and be able to debug with PyCharm.

Happy debugging!

# Debug Django tests

### Test environment preparation

* Login to http://www.ylly.com/accounts/login/ and get familiar with [how dev data and functional tests are working](http://www.ylly.com/docs/ft.html).
* Delete `data/sql/test.dump` if present.
* Open a terminal and from **devops** folder run `yl ssh`, assuming you already have the vagrant box up & running. If you don't, just run `yl up` then `yl ssh` in order to be able to execute commands inside the vagrant box.
* `cd ~/workspace/youlun`. Virtualenv inside vagrant box should be already activated. You should see `(virtualenv)` in front of your shell prompt.
* `./manage.py devdata --data drop --settings=cruise2.settings.ft` - drops the test database.
* `./manage.py devdata --recreate --settings=cruise2.settings.ft` - recreates the test database from scratch, running all migration files.
* `./manage.py devdata --data push --populate --settings=cruise2.settings.ft` - pushes some test data from Traveltek and also a couple of other objects required for a minimal setup.
* `fuser -k -n tcp 8899` - kills the test server if there is any.
* `nohup python manage.py runserver 192.168.33.20:8899 --settings=cruise2.settings.ft &` - start your test server bound to the test database.
* Add this line: `DJANGO_TEST_SERVER_ADDRESS = "http://192.168.33.20:8899"` in your `cruise2/settings/local.py`. Create the file if you don't have it yet.


### Create a Django test run target

We'd like to create our default configuration, so that when we add new Django test run targets we don't have to configure this over and over again, so for changing the default we need to follow these steps:

* Run > Edit Configurations...
* Select Defaults > Django tests from the left side and configure it similar to how we did for the debug server. 
* 