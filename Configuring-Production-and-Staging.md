## Introduction

Production is the 'live' site that is seen by customers. Its database is our Point of Truth (POT) where pages are updated and other data is expected to persist and be used over time.

Staging is the 'soon to be in production' site that is only seen by developers. Staging exists for testing and review of changes that are ultimately destined for the live site. While we should really only use if for stuff that is 'intended to be moved to production', we are currently free to use it for experimental changes etc. as necessary. If it becomes necessary, we can also create various testing sites for experimental purposes as needed, keeping staging for its real role: Staging is the place where updates are 'staged' for final acceptance into production.

The final staging tests should always include running the code against a new snapshot of the live database to ensure that any database upgrades are working correctly. The data in staging must be considered as transient. If new development supplied data is needed in production, it will be migrated there using fixtures or additional scripts.

Staging is protected by a simple authentication check (not intended for security and not to be confused with logging in to the actual site - just to make sure bots and casual visitors don't end up trying to use it). A dialog box will open when the site is accessed and the following credentials can be used to gain access (these credentials can generally be cached on the local browser to avoid needing to frequently re-enter them):

username: cccs  
password: letmein

The staging database may be wiped and modified during testing.

## Setup

Setting up the production site or the staging site is very similar to setting up a local working copy. The only differences are;

* gunicorn rather than django-admin.py creates and manages the django process, and that
* an nginx configuration points http and https at the django process, rather than you accessing it directly.

Setting up nginx and gunicorn are covered briefly in [[Installation]]. This note deals with where and how we currently deploy staging and production and covers these topics in more detail. Eventually, these operations will be probably be covered by a fabfile script but it is always good to know how to go through it manually.

[Nginx](http://nginx.org/) is used because it serves all the static stuff really quickly and can dispatch incoming requests to the process really efficiently.

[Gunicorn](http://gunicorn.org/) is used because it spawns and manages worker processes to deal with the incoming requests rather than having everything happen in a single process. This means that the site can handle concurrent requests.

The staging and production site code base sits in a working copy under the webcore user on the server. 'git pull' is used to pull in the desired release. Work is not normally done in these working copies but keeping them as such makes sure that the pull can efficiently just retrieve the changes needed to bring them up to the desired version.

### Set up the virtual environment

Setting up the virtualenv and working copy must be done for each site and is covered in [[Installation]].

### Set up the database

Sites can share databases or have their own depending upon their specific settings. Database setup is covered in [[Installation]].

Drop the target database before copying if it already exists.

### Set up nginx

To set up nginx, we first ensure that there is a suitable configuration file in the repo under our [_deploy](https://github.com/cccs-web/core/tree/master/_deploy) folder. Then we link this file into the nginx sites-available, and link that link into the sites-enabled. The extra link step keeps everything clear and comprehensible for admins coming in from a purely nginx angle.

### Setup upstart

Upstart is Ubuntu's preferred start up manager. It controls the starting of processes that are intended to run whenever the server is running. It is entirely possible to start such processes manually but then if there is no upstart configuration for them, the processes would need to be manually restarted every time the server is started.

We first ensure there is a suitable upstart configuration in the repo under the [_deploy](https://github.com/cccs-web/core/tree/master/_deploy) folder. Unfortunately, upstart processes must run as root so we can't link our upstart configuration into the upstart folders, we have to copy it. Thus for example with staging:
```
/etc/nginx/sites-enabled # cd /etc/init
/etc/init # cp /home/webcore/staging/_deploy/staging/upstart.conf webcore_staging.conf
```

### Special stuff for staging

Staging has some special requirements at the moment:

#### Using our mezzanine fork

Mezzanine 3.1.3 does not support multilingual features. [Our fork](https://github.com/cccs-web/mezzanine) does (it is based on a fork of mezzanine that integrates django-modeltranslation into mezzanine).

To support this, the requirements.txt has been updated appropriately and our mezzanine fork has been deployed to 'mezzanine' in webcore's root folder (which is where requirements.txt will look for it).

> This complication allows changes to our mezzanine fork to be easily carried into staging... although more work will be needed if/when we want to keep these changes isolated from production. In the longer term this should be resolved by pulling the relevant version of our mezzanine fork in the requirements.

#### Updating the staging database

Staging uses a snapshot of the cccs database placed in cccs_staging. To update the snapshot:
```
~ $ psql -c 'CREATE DATABASE cccs_staging WITH TEMPLATE cccs OWNER cccs;'
CREATE DATABASE
~ $ sudo -iu cccs
(staging)cccs:~/staging $ django sync_translation_fields
...(say yes to everything...
(staging)cccs:~/staging $ django update_translation_fields
...
```

If necessary, `DROP DATABASE cccs_staging;` first.

### Updating

It is unusual to need to update the upstart configuration. If this has changed you will need to manually copy the new file into the upstart configuration folder as shown above.

It is unusual for the nginx configuration to change but if it does, nginx will need to be reloaded after the update:
```
/etc/nginx # service nginx reload
Reloading nginx configuration: nginx.
```

It is unusual for the requirements to change but if they do, they must be updated with:
```
(staging)webcore:~/staging $ pip install -r requirements.txt
```
If there are significant database changes or other issues, you can stop the site service before upgrading with
```
~ $ sudo service webcore_production stop
webcore_production stop/waiting
```

#### Pull the code you want

Go into the appropriate user and virtual environment and execute an appropriate git pull.

#### Collect Static files

If static files may have changed (generally CSS files, Javascript files or perhaps special site image files), use collectstatic to update the static files.

If in doubt, you can just execute the `django collectstatic` command - it will do nothing if there are no changed or new static files to deal with.

#### Sync or migrate the database

If the models have changed or been added to, it may be necessary to sync or migrate the database. `django syncdb` is generally what is needed for development but we're likely to start using South quite soon and then `django migrate` will become the command needed. The use of django-modeltranslation may mean that there are additional translation fields that also require synchronisation. Thus the full command set (which you can always do to be on the safe side) is:
```
django syncdb
django migrate  # unknown until South is enabled
django sync_translation_fields
django update_translation_fields
```

#### Restart the site service

After upgrading you will need to either restart the site service or start it as appropriate:
```
~ $ sudo service cccs_production restart
cccs_production stop/waiting
cccs_production start/running, process 16379
```
(also cccs_abadi, cccs_staging)