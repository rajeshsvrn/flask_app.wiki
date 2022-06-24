How to deploy python application on apache2 aws ubuntu instance


$ sudo apt-get update
$ sudo apt-get install apache2
$ sudo apt-get install libapache2-mod-wsgi
$sudo apt-get install libapache2-mod-wsgi-py3


$ sudo apt install python3.8
$ sudo apt-get install python-pip3
$ sudo pip3 install flask

clone the repo from git hub : 

$ mkdir ~/flask_app
$ sudo ln -sT ~/flask_app /var/www/html/flask_app

Create .wggi
#flaskapp.wsgi
import sys
sys.path.insert(0, '/var/www/html/flask_app')

#file and app name
from app import app as application

#updating config file

/etc/apache2/sites-enabled/000-default.conf

WSGIDaemonProcess flaskapp threads=5
WSGIScriptAlias / /var/www/html/flask_app/flaskapp.wsgi

	<Directory flask_app>
		WSGIProcessGroup app
		WSGIApplicationGroup %{GLOBAL}
        	Order deny,allow
		Allow from all
	</Directory>

