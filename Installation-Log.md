## Detailed Web Server Installation Log (for Ubuntu x64 14.04.3)

* sudo su
* apt-get update

* apt-get install python-pip sqlite3 apache2 libapache2-mod-wsgi
* pip install https://github.com/troeger/opensubmit/releases/download/0.5.0/opensubmit-web-0.5.0.tar.gz

* opensubmit-web configure
* nano /etc/opensubmit/settings.ini 
--* HOST: http://localhost # use HTTP
--* MEDIA_ROOT: /var/lib/opensubmit/submissions
--* DATABASE_NAME: /var/lib/opensubmit/submit.db
* opensubmit-web configure

* nano /etc/apache2/sites-enabled/000-default.conf 
--* Insert "Include /etc/opensubmit/apache24.conf" after "#Include conf-available/serve-cgi-bin.conf"
* service apache2 restart

* opensubmit-web createsuperuser

* Open "http://localhost/submit" in browser
* Open "http://localhost/submit/admin" in browser and log in