These instructions are for Ubuntu 12.04 LTS although we've also managed to get things up and running on 14.04 LTS.

## Set up the server environment

1. If using the server edition of Ubuntu, [enable the universe repository](https://help.ubuntu.com/community/Repositories/CommandLine).

1. Install linux packages:

        sudo apt-get install libamd2.2.0 libblas3gf libc6 \
        libgcc1 libgfortran3 liblapack3gf libumfpack5.4.0 libstdc++6 \
        build-essential gfortran libatlas-dev \
        python python-all-dev gcc g++ libblas-dev liblapack-dev libevent-dev

   **NOTE**: Some of the packages may not load.  Ubuntu 14.04 has trouble with `libamd2.2.0` and `libumfpack5.4.0`.  If that is the case, just remove the offending packages.  It's unlikely that you'll enocounter bugs (and if you do, it's likely you'll know how to fix them). 

3. Fix image libraries

   Ubuntu has these in an 'unusual' location for debian, so the following links ensure that things like Pillow find them.

        sudo ln -s /usr/lib/x86_64-linux-gnu/libjpeg.so /usr/lib
        sudo ln -s /usr/lib/x86_64-linux-gnu/libfreetype.so /usr/lib
        sudo ln -s /usr/lib/x86_64-linux-gnu/libz.so /usr/lib

1. Install the geospatial libraries

        sudo apt-get install binutils libproj-dev gdal-bin libgeo-proj4-perl libjson0-dev

1. [Install PostGIS](http://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS20Ubuntu1204)

   * For Ubuntu 12.04*: 

        sudo apt-add-repository ppa:ubuntugis/ppa
        sudo apt-get update
        sudo apt-get install postgres9.1-postgis
        sudo apt-get install postgresql-server-dev-9.1

   * For Ubuntu 14.04*: 

        ~ $ sudo apt-add-repository ppa:ubuntugis/ppa
        ~ $ sudo apt-get update
        ~ $ sudo apt-get install postgresql-9.3-postgis-2.1
        ~ $ sudo apt-get install postgresql-server-dev-9.3

1. [Install Git](http://git-scm.com/book/en/Getting-Started-Installing-Git):

        ~ $ apt-get install libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev
        ~ $ sudo apt-get install git 

1. Install pip

    **NOTE:** PIP is used to conveniently install Python modules needed for the project. If 'which pip' returns a path to pip, it is already installed. If it is not installed, follow these instructions:

   get 'distribute_setup.py': 

        ~ $ wget http://python-distribute.org/distribute_setup.py
        ~ $ sudo python distribute_setup.py 
   verify `easy install`:

        ~ $ which easy_install
        >> /usr/local/bin/easy_install
   install `pip`:

        ~ $ sudo easy_install pip
   verify `pip`:

        ~ $ which pip
        >> /usr/local/bin/pip

1. [Install virtualenwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/install.html)
Install `virtualenvwrapper` with `sudo`.

1. Create a new virtual environment and work within it

        mkvirtualenv cccs

   **NOTE:** If the `mkvirtualenv` returns a "command not found" error, follow these steps:
   - check that `virtualenvwrapper.sh` is in `/usr/local/bin`; if not, use `locate virtualenvwrapper.sh` and then `ln -s` to the install location
   - use the `source` command to pass the contents of 'virtualenvwrapper.sh'to the Tcl interpreter:
        ~ $ source /usr/local/bin/virtualenvwrapper.sh
   - verify that this works by re-running the virtualenv command:
        ~ $ mkvirtualenv abadi
   - exit virtualenv and `echo` the `source` command into the local user's `.bashrc`:
        ~ $ deactivate
        ~ $ echo 'source /usr/local/bin/virtualenvwrapper.sh' >> .bashrc
   - verify contents of `.bashrc`
        ~ $ tail .bashrc

1. Clone the repository and install the requirements

         (cccs)~ $ git clone git@github.com:cccs-web/core.git cccs_web
         (cccs)~ $ cd cccs_web
         (cccs)~/cccs_web $ pip install -r requirements.txt

This installs Django, Mezzanine and the other required Python modules.

Obtain a copy of local_settings.py and place it in ~/cccs_web/core.


## Configure the virtual environment

To work with the application without needing to directly invoke 'manage.py':

1. Switch to the virtual environment.

        workon cccs

1. In the root directory (the working copy clone target), set up the project and add the folder to the path.

        cd cccs_web
        setvirtualenvproject cccs_web
        add2virtualenv .
   This will move you into this directory when you 'workon' the virtualenv in future and it will ensure that python searches for modules in this directory.

1. Set the default settings module

        (cccs) ~/cccs_web $ echo 'export DJANGO_SETTINGS_MODULE=core.settings' >> ~/.virtualenvs/cccs_web/bin/postactivate
   **NOTE:** This command may need editing for your particular set-up. It adds the assignment of the DJANGO_SETTINGS_MODULE to the python module responsible for supplying the django settings.  For the mapping app, use:

        (cccs) ~/cccs_web $ echo 'export DJANGO_SETTINGS_MODULE=core.settings.local' >> ~/.virtualenvs/cccs_web/bin/postactivate

1. alias django into your `~/.bashrc` (`alias django='django-admin.py'`)

## Set up postgresql

Postgres can be fiddly to set up. Google is your friend.

1. Switch to postgres and add yourself as a super user:

        ~ $ sudo -iu postgres
        ~ $ psql -c 'CREATE USER <username> WITH SUPERUSER;'

2. Add the cccs database and user.

         ~ $ psql -c "CREATE USER cccs WITH PASSWORD 'password';"

This is most likely going to be achieved by using a dump of an existing database:

To make the database dump use pg_dump on an existing server with a valid cccs database thus:

        ~ $ pg_dump -o -Fc cccs >>> cccs.pg_dump

Then restore it on the target system thus:

        ~ $ pg_restore -d postgres -C cccs.pg_dump

Then ensure that the user has full access:

        ~ $ psql -c "GRANT ALL PRIVILEGES ON cccs TO cccs;"

If creating a database from scratch:

         (cccs_web)~ $ django createdb

Then postgis enable the result:

         (cccs_web)~ $ psql cccs
         cccs=# CREATE EXTENSION postgis;
         cccs=# CREATE EXTENSION postgis_topology;

The cccs user must use md5 rather than peer access for postgres. Edit /etc/postgresql/9.3/main/pg_hba.conf and add a line for cccs with md5 access specified.

## Install Nginx and upstart job

This is for public facing servers only.

         ~ $ sudo apt-get install nginx
         ~ $ sudo ln -s /home/<user>/production/_deploy/production_nginx /etc/nginx/sites-available/production
         ~ $ sudo ln -s /etc/nginx/sites-available/production /etc/nginx/sites-enabled/production
         ~ $ sudo service nginx restart
         ~ $ sudo cp production/_deploy/production_upstart.conf /etc/init/webcore_production.conf
         ~ $ sudo service webcore_production start