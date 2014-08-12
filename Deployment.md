# Deployment
Deployment covers the specific action of setting a site up that uses our Django configuration. This example is done with the respect site but should apply with appropriate naming to every installation.

This assumes that the server is [[installed | Installation]]. There is some overlap between the installation instructions which include details for a local installation and these deployment notes.

In order to keep everything tidy in the repository, there is typically a top level folder called deploy which will contain the specific deployment files for a given deployment. These will be the nginx configuration file, the upstart job file, a gunicorn configuration file and the demon script used to launch gunicorn from the upstart job.

> **note**: One day I'll probably combine the demon script with the upstart job but upstart jobs are notoriously difficult to debug so I've separated them for the time being so that the upstart job can be kept as simple as possible.

# Outline
We create a user that can pull the code from the repository and that will have the necessary access rights to run the service (but no more).

We create the required database user and database.

We create one or more working copies of the project in the user's home directory and link up the necessary nginx and upstart jobs to ensure that the site is served and the required processes restart when the server is restarted.

# Procedure

## Create User
The username is chosen to reflect the primary name of the service. This will often be a simple abbreviation of the domain name.

Add the user using `adduser <username>`. Default everything.

### Create the user keys
The user requires an identity to use for the deployment key used to obtain the working copies from git.
```
respect:~ $ mkdir .ssh
respect:~ $ cd .ssh
respect:~/.ssh $ ssh-keygen -t rsa -C "paul.whipp@gmail.com"
<default everything. Do not use a passphrase>
respect:~/.ssh $ cat id_rsa.pub
ssh-rsa AAAA...5Tt15 paul.whipp@gmail.com

Copy the displayed key into github as a deploy key. This grants the user read access so that it can pull from git.

## Create the working copy
Each site needs a working copy of the source. We use a working copy rather than a simple copy of the source so that updates can take full advantage of git's compression and patching.

The working copy is cloned into a working copy whose root folder name reflects the use to which the working copy will be put. Thus for the live, production site we use the name 'production', for a staging site we use 'staging', for a continuous integration site we use 'ci'.

```
respect:~/.ssh $ git clone git@github.com:cccs-web/respect.git production
...
```

## Create the virtualenv
The virtual environment contains the python modules used by the site and is used to conveniently specify the default settings that are used.

By convention we name the virtualenv with the same name used for its associated working copy. In some cases (such as using alternative python file versions or settings files but the same working copy), suffixes may be added to clarify the name.

> **note**: The staging site uses its own database (hence has its own settings) and its own branch ('staging'). Thus we create a separate working copy and virtual env for it. 
```
respect:~ $ mkvirtualenv production
