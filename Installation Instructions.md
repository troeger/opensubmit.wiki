## Web Server

* Download the latest source code release of the web application.
* Unpack it somewhere in a folder that your web server can access.
* Run `pip install -r requirements.txt`.
* Copy _settings.ini.template_ to _/etc/opensubmit/settings.ini_ and edit it according to your local needs. 
* Run `manage.py migrate` to create / update the configured database. On creation, this will also establish an administrator account.
* Configure your web server to serve OpenSubmit as WSGI application.
* Perform a login into the teacher backend. Create some teacher accounts according to the [[user management instructions|User Management]]. Student logins are created automatically by the OpenID login functionality.

Here is a typical WSGI configuration for Apache:

      WSGIScriptAlias /opensubmit <src_dir>/opensubmit/wsgi.py
      WSGIDaemonProcess opensubmit
      WSGIProcessGroup  opensubmit
      Alias /opensubmit/static    <src_dir>/opensubmit/static

## Test machines for student code

* Download the latest source code release of the executor application.
* Choose a dedicated machine beside the web server. This will compile (and run) the student submissions.
* Install the script from _/jobexec_ there.
* Think again. IT WILL RUN THE STUDENT SUBMISSIONS. Perform all neccessary security precautions, such as network isolation and limited local rights.
* Adjust [executor.cfg](https://github.com/troeger/opensubmit/blob/master/jobexec/executor.cfg.template) according to your needs.
* Add _executor.py run_ to cron, so that it regulary asks the web server for fresh work. We have good experiences with a 30s interval.
* Run _executor.py register_ once, in order to register your test machine in the OpenSubmit web server.