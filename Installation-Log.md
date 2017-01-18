***

Please note that this an **outdated** note from one of the developers. The **official installation procedure** is described [here](https://github.com/troeger/opensubmit/wiki/Installation-Instructions)

***


## Detailed Web Server Installation Log (for Ubuntu x64 14.04.3)

* sudo su
* apt-get update

* apt-get install python-pip sqlite3 apache2 libapache2-mod-wsgi
* pip install https://github.com/troeger/opensubmit/releases/download/0.5.0/opensubmit-web-0.5.0.tar.gz

* opensubmit-web configure
* nano /etc/opensubmit/settings.ini 
 * HOST: http://localhost # use HTTP
 * MEDIA_ROOT: /var/lib/opensubmit/submissions
 * DATABASE_NAME: /var/lib/opensubmit/submit.db
* opensubmit-web configure

* nano /etc/apache2/sites-enabled/000-default.conf 
 * Insert "Include /etc/opensubmit/apache24.conf" after "#Include conf-available/serve-cgi-bin.conf"
* service apache2 restart

* opensubmit-web createsuperuser

### Validate install:
* open "http://localhost/submit" in browser
 * register new user with OpenID-Provider
 * fill all fields
* open "http://localhost/submit/admin" in another browser (or same browser in incognito mode)
 * log in as admin (default is root)
* edit the new user to be a teacher (click _Users_, then the one you logged in as in the first browser)
 * check _Staff _status
 * no **not **check _Superuser_ status
 * add to _Student Tutors_ and _Course Owners_ group
 * add permission "opensubmit | course | can add course" (otherwise only the admin can create new courses)
* open "http://localhost/submit/teacher/" in first browser
 * add new courses and assignments as you like :)
