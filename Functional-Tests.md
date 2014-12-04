* Functional tests here means the tests in python format which are created by backend developers.

* Functional tests will test the items based on our acceptance criteria in the project management system(TP now).

* Frontend developers don't need to write functional tests currently, but they need to maintain them to keep them up-to-date with the latest frontend changes(often only html structure changes).

* To run functional tests on your local dev, ssh into vagrant, enter "cruisedev" dir, then follow these steps:
    * `rm data/sql/test.dump`
    * `./run_tests.sh`

    If everything is ok, the output message will be kind of like this:

        DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:1069
        ...DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:0
        DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:1095
        ..DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:0
        .....DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:1090
        ..DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:0
        DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:1054
        ....DEBUG:pyvirtualdisplay.abstractdisplay:DISPLAY=:0

        ----------------------------------------------------------------------
        Ran 71 tests in 386.187s

        OK
        Server killed
        (virtualenv)vagrant@vagrant-ubuntu-trusty-64:~/cruisedev$

    Otherwise, you need to check the error message and try to find out why it failed, you might need backend developers' help here.

* Frontend developers should always consider not to break the already existing backend functional tests, after one feature(or hotfix, etc.) has been finished developing, try to run tests on your local dev environment and make sure the tests are not affected by the changes to the html structure, try to fix them if they are failed, ask the test author for help if necessary.