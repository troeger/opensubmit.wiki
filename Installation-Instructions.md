## General

OpenSubmit runs with Python 3.6 or newer versions. There is no backward compatbility to older versions of Python.

## Developers

  * Install Python3.6 or newer
  * Clone the opensubmit repository
  * Install a virtualenv with `python3 -m venv venv`
  * Enter the virtualenv with `source venv/bin/active`
  * Run `make tests` to install all dependencies and run all tests
  
## Web Server (opensubmit-web)

* From PIP (recommended):
  * Run `pip install opensubmit-web` as root or in a VirtualEnv environment. If you get error messages about unresolved dependencies, try running `pip install -U opensubmit-web`. PIP should come as part of your Python installation.
* From GitHub:
  * Download the [latest release](https://github.com/troeger/opensubmit/releases/latest) of the web application.
  * Run `pip install <downloaded file>` as root or in a VirtualEnv environment. If you get error messages about unresolved dependencies, try running `pip install -U <downloaded file>`.
* Run `opensubmit-web configure` and follow the instructions.  You can run the script multiple times to check your settings in _/etc/opensubmit/settings.ini_. It will tell you which configuration options must be adjusted for your installation. 
* The default database is SQLite. You can use an empty MySQL, PostgreSQL or Oracle database instead, just change _/etc/opensubmit/settings.ini_ accordingly.
* Configure your web server. An example configuration snippet for Apache 2.4 with mod_wsgi is generated into _/etc/opensubmit/apache24.config_, based on your configuration. You can [include](http://httpd.apache.org/docs/2.4/en/mod/core.html#include) this file in some [virtual host configuration](http://httpd.apache.org/docs/2.4/vhosts/examples.html). 
* Run `opensubmit-web createsuperuser` to get an admin account.
* Try to authenticate as student at `[your OpenSubmit URL]`. Remember that all front-end authentication methods are configured in _/etc/opensubmit/settings.ini_.
* Perform a back-end login at `[your OpenSubmit URL]/admin`. Configure some teacher and tutor accounts according to the [[user management instructions|User Management]], by giving existing users the according roles.

## Test machines for student code (opensubmit-exec)

* Choose a dedicated machine beside the web server. This will compile (and run) the student submissions.
* Think again. IT WILL RUN THE STUDENT SUBMISSIONS. Perform all neccessary security precautions, such as network isolation and limited local rights.
* From PIP:
  * Run `pip install opensubmit-exec` as root or in a VirtualEnv environment. If you get error messages about unresolved dependencies, try running `pip install -U opensubmit-exec`.
* From GitHub:
  * Download the [latest release](https://github.com/troeger/opensubmit/releases/latest) of the executor.
  * Run `pip install <downloaded file>` as root or in a VirtualEnv environment. If you get error messages about unresolved dependencies, try running `pip install -U <downloaded file>`.
* Run `opensubmit-exec configure` and follow the instructions. Make sure that you adjust _/etc/opensubmit/executor.ini_ correctly. You can run the script multiple times to check your configuration.
* Add a call to `opensubmit-exec run` to cron, so that it regulary asks the web server for fresh work. We have good experiences with a 30s interval. You can also do it manually for testing purposes.

Smart students may try to connect to their own machines from their code, mainly to copy tutor validation scripts. An easy prevention mechanism for that is the restriction of your test machine routing to the OpenSubmit web server only. 