## Installation of the web application

* Download the latest source code release of the web application.
* Unpack it somewhere in a folder that your web server can access.
* Run `pip install -r requirements.txt`.
* Copy _settings.ini.template_ to _/etc/opensubmit/settings.ini_ and edit it according to your local needs. 
* Run `manage.py migrate` to create / update the configured database. On creation, this will also establish an administrator account.
* Configure your web server to serve OpenSubmit as WSGI application.
* Perform a login into the teacher backend. Create some teacher accounts according to the [[user manual|User Manual]]. Student logins are created automatically by the OpenID login functionality.

Here is a typical WSGI configuration for Apache:

      WSGIScriptAlias /opensubmit <src_dir>/opensubmit/wsgi.py
      WSGIDaemonProcess opensubmit
      WSGIProcessGroup  opensubmit
      Alias /opensubmit/static    <src_dir>/opensubmit/static
