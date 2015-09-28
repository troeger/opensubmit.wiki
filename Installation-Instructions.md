## Web Server

* Download the [latest release](https://github.com/troeger/opensubmit/releases/latest).
* Run `pip install <downloaded file>` as root, or in a VirtualEnv environment. If you get error messages about unresolved dependencies, try running `pip install -U <downloaded file>`.
* Run `opensubmit install_web` and follow the instructions. Make sure that you adjust _/etc/opensubmit/settings.ini_ according to your environment. You can run the script multiple times to check your settings.
* Configure your web server. An example configuration snippet for Apache 2.4 with mod_wsgi is generated into _/etc/opensubmit/apache24.config_, based on your configuration. You can [include](http://httpd.apache.org/docs/2.4/en/mod/core.html#include) this file in some [virtual host configuration](http://httpd.apache.org/docs/2.4/vhosts/examples.html). 
* Perform a login into the teacher backend. Create some teacher accounts according to the [[user management instructions|User Management]]. Student logins are created automatically on first login.

## Test machines for student code

* Choose a dedicated machine beside the web server. This will compile (and run) the student submissions.
* Think again. IT WILL RUN THE STUDENT SUBMISSIONS. Perform all neccessary security precautions, such as network isolation and limited local rights.
* Download the [latest release](https://github.com/troeger/opensubmit/releases/latest).
* Run `pip install <downloaded file>` as root, or in a VirtualEnv environment.
* Run `opensubmit install_executor` and follow the instructions. Make sure that you adjust _/etc/opensubmit/executor.ini_ correctly. You can run the script multiple times to check your configuration.
* Add a call to `opensubmit executor` to cron, so that it regulary asks the web server for fresh work. We have good experiences with a 30s interval. YOu can also do it manually for testing purposes.