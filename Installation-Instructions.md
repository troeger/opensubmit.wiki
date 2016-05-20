## Web Server (opensubmit-web)

* From PIP:
  * Run `pip install opensubmit-web` as root or in a VirtualEnv environment. If you get error messages about unresolved dependencies, try running `pip install -U opensubmit-web`.
* From GitHub:
  * Download the [latest release](https://github.com/troeger/opensubmit/releases/latest) of the web application.
  * Run `pip install <downloaded file>` as root or in a VirtualEnv environment. If you get error messages about unresolved dependencies, try running `pip install -U <downloaded file>`.
* Run `opensubmit-web configure` and follow the instructions. Make sure that you adjust _/etc/opensubmit/settings.ini_ according to your environment. You can run the script multiple times to check your settings.
* Configure your web server. An example configuration snippet for Apache 2.4 with mod_wsgi is generated into _/etc/opensubmit/apache24.config_, based on your configuration. You can [include](http://httpd.apache.org/docs/2.4/en/mod/core.html#include) this file in some [virtual host configuration](http://httpd.apache.org/docs/2.4/vhosts/examples.html). 
* Run `opensubmit-web createsuperuser` to get an admin account.
* Let some people authenticate themselves, so that new users are created.
* Perform a login into the backend. Create some teacher accounts according to the [[user management instructions|User Management]], by giving existing users the according roles.
* You can also check out our [example installation log](https://github.com/troeger/opensubmit/wiki/Installation-Log)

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