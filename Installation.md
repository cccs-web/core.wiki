## Set up the server environment

1. If using the server edition of Ubuntu, [enable the universe repository](https://help.ubuntu.com/community/Repositories/CommandLine):

	~ $ sudo apt-get install libamd2.2.0 libblas3gf libc6 libgcc1 libgfortran3 \
	  liblapack3gf libumfpack5.4.0 libstdc++6 build-essential gfortran \
	  libatlas-dev libatlas3-base python python-all-dev gcc g++ libblas-dev \
	  liblapack-dev libevent-dev

2. Install the geospatial libraries

	~ $ sudo apt-get install binutils libproj-dev gdal-bin libgeo-proj4-perl libjson0-dev


3. [Install PostGIS](http://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS20Ubuntu1204)

	~ $ sudo apt-get install postgresql-9.1 postgresql-contrib-9.1 postgresql-server-dev-9.1 libpq-dev
	...
	~ $ sudo apt-get install python-software-properties
	...
	~ $ sudo apt-add-repository ppa:ubuntugis/ubuntugis-unstable
	...
	~ $ sudo apt-get update
	...
	~ $ sudo apt-get install postgresql-9.1-postgis-2.0

4. [Install Git](http://git-scm.com/book/en/Getting-Started-Installing-Git):

	~ $ apt-get install libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev 
	...
	~ $ sudo apt-get install git 

5. [Install virtualenwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/install.html)

6.[Install Django](https://www.digitalocean.com/community/articles/installing-django-on-ubuntu-12-04--4)
	~ $ apt-get install python-imaging python-pythonmagick python-markdown python-textile python-docutils
	~ $ sudo apt-get install python-django

7. [Install Mezzanine](https://www.digitalocean.com/community/articles/how-to-install-and-get-started-with-django-based-mezzanine-cms-on-ubuntu)

## Set up the database and user
Add the database and database user:

    psql -c "CREATE USER cccs WITH PASSWORD 'password';"
    psql -c "CREATE DATABASE cccs WITH OWNER cccs;"


## Set up the web application file directory

- initialized empty Git repository in /var/www/ by running `git init`

- [clone GitHub repository](https://help.github.com/articles/create-a-repo) to your local environment using `git clone git://github.com/cccs-web/core.git 'local_repo'`
  - Success.
- [install Mezzanine ](https://www.digitalocean.com/community/articles/how-to-install-and-get-started-with-django-based-mezzanine-cms-on-ubuntu) to /var/www/production/mezzanine_env/

## Install Nginx

- we followed Step 5 [in this article](https://www.digitalocean.com/community/articles/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-12-04) by `sudo vi /etc/php5/fpm/php.ini`  then setting `cgi.fix_pathinfo=0` followed by `sudo vi /etc/php5/fpm/pool.d/www.conf` and replacing `listen = /var/run/php5-fpm.sock` with `listen = /var/run/php5-fpm.sock`; this changed my error message to 'cannot connect to database'; restarted mysql - everything running smoothly.

## Configure local settings
