**These instructions are only meant for Fidus Writer developers and are only updated when we know that there are new developers. They can therefore be out of date every now and then. Please file an issue if that is the case for you and you want to do some Fidus Writer related development.**


**Please make sure, that you only use root permissions where advised. Otherwise, the installation will fail!**


**Note 2022-12-18:** Fidus Writer currently requires Node 18+, which is present in Ubuntu 22.10+. For running it on previous versions of Ubuntu, you will additionally need to install a newer version of Node than what is included in the official packages.


Create a virtual environment
----
Fidus Writer requires a lot of extra dependencies and the package managers of various Linux distributions don't always have the required versions available. You therefore need to set up a virtual environment in which only dependencies for your Fidus Writer installation are kept. To do so:

1. Make sure you have the required Ubuntu package by running:

  > `sudo apt install python3-venv`

2. Create a virtual environment. The following command will create an environment called "venv" in the current directory:

  > `python3 -m venv  venv`

3. Activate the virtual environment for the current session with this command:

  > `source venv/bin/activate`

4. Upgrade wheel:

  > `pip3 install --upgrade pip wheel`

Whenever you run any of the below commands, make sure to first run step 3 again in the current console in order to enter the virtual environment.

Simple install
----

The following are instructions working on Ubuntu 18.04. Make adjustments as needed for other systems.

**Please make sure, that you only use root permissions where advised. Otherwise, the installation will fail!**

1. Install the development packages of libjpeg, gettext, zlib, python, npm and the python virtual environment creator by running:

  > `sudo apt install libjpeg-dev python3-dev python3-pip gettext zlib1g-dev git npm nodejs build-essential`

2. Install Fidus Writer with the plugins you want. For example to install it with the book and ojs plugins do:

  > `pip install fiduswriter[books,ojs]`

3. Create a project folder and enter it:

    > `mkdir fiduswriter`
    > `cd fiduswriter`

4. Get a copy of the configuration file by running:

    > `fiduswriter startproject`

5. Edit the configuration.py file that was created in your folder. Make sure to add all the plugins you want to `INSTALLED_APPS` (see instructions for individual plugins). If you want non-administrative users to have access to the template screen, then add `"user_template_manager"` to `INSTALLED_APPS` as well.

6. Initiate the database and transpiled files by running:

    > `fiduswriter setup`

7. Set up an admin user by typing:

  > `fiduswriter createsuperuser`

8. Start the Fidus Writer server by typing:

  > `fiduswriter runserver`

9. In your browser, navigate to http://localhost:8000/ and log in.

10. Notice that emails sent to the user appear in the console until an SMTP backend is configured (see below).

Advanced options
----

### Configuration ###

To make any kinds of configurations to how your server is running, copy the file configuration.py-default to configuration.py. Then add any changes to the configuration in the configuration.py file.


### Setup SMTP for the email:

  1. In the configuration.py file, edit the lines that start with "EMAIL" uncommenting and adding your server configuration. Depending on your server setup you may also need to configure DEFAULT_FROM_EMAIL

### Use a MySQL server instead of sqlite:

  1. Install the libmysql development package. On Debian/Ubuntu, you can do this by executing:

    > `sudo apt install libmysqlclient-dev`

  2. While inside your Fidus Writer virtualenv, install the python requirements specific to MySQL:  

    > `pip3 install mysqlclient`

  3. Create a database and a user with access to it, making sure that the characterset of the database is set to UTF8. Check here http://www.debuntu.org/how-to-create-a-mysql-database-and-set-privileges-to-a-user/ for how to create a database and set up user privileges. Make sure that when you create the database, you specify the characterset:

    > `create database DBNAME character set utf8mb4;`

  4. Copy configuration.py-default to configuration.py, uncomment and fill out the section entitled "DATABASES".

### Use a PostgreSQL server instead of sqlite:

  1. Install the PostgreSQL development package. On Debian/Ubuntu, you can do this by executing:

    > `sudo apt install libpq-dev`

  2. While inside your Fidus Writer virtualenv, install the python requirements specific to PostgreSQL:  

    > `pip3 install -r postgresql-requirements.txt`

  3. Create a database and a user with access to it, making sure that the encoding of the database is set to UTF8. Check http://www.postgresql.org/docs/9.4/static/sql-createrole.html and http://www.postgresql.org/docs/9.4/static/sql-createdatabase.html for how to create a user and a database. Make sure that when you create the database, you specify the encoding:

    > `CREATE DATABASE dbname OWNER dbuser ENCODING 'utf8';`

  4. Copy configuration.py-default to configuration.py, uncomment and fill out the section entitled "DATABASES".

### Run the Fidus Writer server on an alternative port:

  Instead of starting the server with:

  > `fiduswriter runserver`

  Specify the port number like this:

  > `fiduswriter runserver 9000`

  9000 is the port number that this server listens on.

### Upgrade:

  1. Before upgrading, make a copy of your database and the media folder and the configuration.py file.

  2. Upgrade Fidus Writer and its plugins. If you want the books and ojs plugins, do:

    > `pip install fiduswriter[ojs,books] --upgrade`

  4. If there are changes to the JavaScript source code of Fidus Writer or the databases, you need to run:

  > `fiduswriter setup`

  5. Restart your Fidus Writer server.

  6. Update all the documents again to the latest document version. An administrator needs to navigate to `/document/maintenance/` on your server using a browser. Or look for the maintenance link at the bottom of your admin page.