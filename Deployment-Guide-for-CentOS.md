(Tested on CentOS 6.5)    

This project needs Python2.7, Django1.7 and mod_wsgi compiled by Python2.7+, and in CentOS 6.5 they have to be manually installed.

* [Install and Run on Development Environment] (/hotdogee/django-blast/wiki/Deployment-Guide-for-CentOS#install-and-run-on-development-environment)
 * [Install RabbitMQ Server] (/hotdogee/django-blast/wiki/Deployment-Guide-for-CentOS#install-rabbitmq-server)
 * [Install Python 2.7.8 and PIP Packages] (/hotdogee/django-blast/wiki/Deployment-Guide-for-CentOS#install-python-278-and-pip-packages)
  * [Run on Develop Environment] (/hotdogee/django-blast/wiki/Deployment-Guide-for-CentOS#run-on-development-environment)    
  * [Enable the Dequeuing Process] (/hotdogee/django-blast/wiki/Deployment-Guide-for-CentOS#enable-the-dequeuing-process)
* [Run on Apache HTTP Server] (/hotdogee/django-blast/wiki/Deployment-Guide-for-CentOS#run-on-apache-http-server)    
 * [Install mod_wsgi] (/hotdogee/django-blast/wiki/Deployment-Guide-for-CentOS#install-mod_wsgi)
 * [Apache Configuration] (/hotdogee/django-blast/wiki/Deployment-Guide-for-CentOS#apache-configuration)
* [Using PostgreSQL as Database Backend] (/hotdogee/django-blast/wiki/Deployment-Guide-for-CentOS#using-postgresql-as-database-backend)
* [Using memcached] (/hotdogee/django-blast/wiki/Deployment-Guide-for-CentOS#using-memcached)

## Install and Run on Development Environment
### Install RabbitMQ Server
Reference: <http://www.tecmint.com/install-google-chrome-on-redhat-centos-fedora-linux/>
* Install EPEL package    
 `rpm -Uvh  http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm`
* Install Erlang:    
 `yum install erlang`
* Install RabbitMQ server:    
 `yum install rabbitmq-server`
* To start the daemon by default when system boots, as an administrator run:    
 `chkconfig rabbitmq-server on`
* To start/stop server:    
 `/sbin/service rabbitmq-server start/stop/restart/status..etc`

### Install Python 2.7.8 and PIP Packages    
Reference: <http://toomuchdata.com/2014/02/16/how-to-install-python-on-centos/>
* Install necessary packages:    
```
yum groupinstall "Development tools"
yum install zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel db4-devel libpcap-devel xz-devel
```
* Install python 2.7.8 from source:        
```
wget http://www.python.org/ftp/python/2.7.8/Python-2.7.8.tar.xz
tar xf Python-2.7.8.tar.xz
cd Python-2.7.8    
./configure --prefix=/usr/local --enable-unicode=ucs4 --enable-shared LDFLAGS="-Wl,-rpath /usr/local/lib" 
make && make altinstall
```
`python2.7` should now be installed at `/usr/local/bin`, make sure `/usr/local/bin` is in your `$PATH`
* Install pip       
```
wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py
python2.7 ez_setup.py
wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
python2.7 get-pip.py
pip2.7 install virtualenv
```
* Install pip packages in a separated virtualenv:       
 Here we install pip packages in a virtual environment. Put files under `django-blast`in your project path, such as `path/to/i5k/`. Switch to `/path/to/i5k/virtualenv` and run:    
 `/usr/local/bin/virtualenv py2.7 --python=/usr/local/bin/python2.7`    
 Now we just create a virtual environment called py2.7. Activate it by `source py2.7/bin/activate`, and then install necessary pip packages by:    
```
pip2.7 install -r /path/to/i5k/requirements.txt
```

### Run on Development Environment     
* In `/path/to/i5k/i5k/settings.py`:    
 Set `USE_VIRTUALENV = True` and `VIRTUALENV_ROOT = 'virtualenv/py2.7'`        
* Initialize database by `python2.7 manage.py migrate`, and make sure the permission of `/path/to/i5k/db.sqlite3` is 666
* Run:    
```
python2.7 manage.py migrate
python2.7 manage.py loaddata organism.json
python2.7 manage.py loaddata sequencetype.json
python2.7 manage.py loaddata blastdb.json
python2.7 manage.py loaddata jbrowsesetting.json
python2.7 manage.py runserver
```
and see if <http://localhost:8000> shows    
**(P.S. You still need to enable the dequeuing process to get full functionality of this site)**
### Enable the Dequeuing Process
 Reference: <http://docs.celeryproject.org/en/latest/tutorials/daemonizing.html>
* Set project path in Celery daemon config    
 In `/path/to/i5k/celeryd.sysconfig` and `/path/to/i5k/celerybeat.sysconfig`, modify `CELERYD_CHDIR`, `CELERYD_MULTI`, `CELERYBEAT_CHDIR` and `CELERY_BIN` with your project path. Then    
```
cp /path/to/i5k/celeryd /etc/init.d/
cp /path/to/i5k/celerybeat /etc/init.d/
cp /path/to/i5k/celeryd.sysconfig /etc/sysconfig/celeryd
cp /path/to/i5k/celerybeat.sysconfig /etc/sysconfig/celerybeat
```
* Run the dequeuing process by: 
 `/etc/init.d/celeryd start`    
 `/etc/init.d/celerybeat start`    
 (usage: /etc/init.d/celeryd {start|stop|restart|status})    
 **To start the dequeuing process when system boots, you may want to add celeryd in chkconfig by `chkconfig --add celeryd (celerybeat)`**
* Files of BLAST query results will be stored in `/path/to/i5k/media/blast/task/[task_id]/` and be automatically removed after 7 days.

## Run on Apache HTTP Server    

### Install mod_wsgi
Reference: <https://code.google.com/p/modwsgi/wiki/QuickInstallationGuide>
* Make sure Apache HTTP Server in installed. Stop httpd service if it's running.
* if the built-in mod_wsgi module exists, remove it (`yum remove mod_wsgi`) first, and `yum install httpd-devel`
* install mod_wsgi manually
```
wget https://github.com/GrahamDumpleton/mod_wsgi/archive/4.2.7.tar.gz 
tar -zxf 4.2.7.tar.gz
cd mod_wsgi-4.2.7/  
./configure --with-apxs=/usr/sbin/apxs --with-python=/usr/local/bin/python2.7
make
make install
```
`/usr/lib64/httpd/modules/mod_wsgi.so` will be generated.
### Apache Configuration
Reference: <https://docs.djangoproject.com/en/1.6/howto/deployment/wsgi/modwsgi/>
* In `/path/to/i5k/i5k.conf`, replace `/path/to/` with your real path storing the files. Then    
 `cp /path/to/i5k.conf /etc/httpd/conf.d/` 
* In `/path/to/i5k/i5k/settings.py`, set `USE_PROD_SETTINGS = True`, and configure your `settings_prod.py`
* Before Starting httpd service, collect all static files to `static/` by running `python2.7 manage.py collectstatic`. Then start httpd service, and see if <http://localhost/blast/> works. 
* If errors of "permission denied" or "connection error" show in httpd log, check the following: 
 1. Make sure Apache can read/write/execute `/path/to/i5k` and `/path/to/i5k/media`
 2. Try to disable SELinux by setting `SELINUX=disabled` in `/etc/sysconfig/selinux

### Using PostgreSQL as Database Backend
* Create the user and database for this application. For example:    
```
create user django; 
create database django;
grant all on database django to django;
```
* Allowing connection from the database user by setting your `/var/lib/pgsql/9.3/data/pg_hba.conf`    
* Install pip package `psycopg2`. Path of `pg_config` binary may need to be exported. For example, `export PATH=/usr/pgsql-9.3/bin:"$PATH"`    
* `setting.py`: <https://docs.djangoproject.com/en/1.7/ref/settings/#std:setting-DATABASES>    
* Don't forget the `python manage.py migrate`, `python manage.py loaddata` stuff    

### Using memcached
* Queue status can be provided by installing and activating [memcached](http://memcached.org/) while query is submitted.
* Install and activated memcached
```
yum install memcached
chkconfig memcached on
service memcached restart
```
* To check if memcached is running, `memcached-tool localhost display`
* In `settings.py`, change `USE_CACHE=True`. [reference](https://docs.djangoproject.com/en/1.7/topics/cache)