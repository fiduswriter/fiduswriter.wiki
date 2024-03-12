**The below instructions are likely outdated, although they have not been tested recently. You need recent versions of both Node and Python to run Fidus Writer. See requirements in the CI runner files.**

These instructions are meant for developers who work on the development version of the Fidus Writer source code.

**Please make sure, that you only use root permissions where advised. Otherwise, the installation will fail!**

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

Installation
----

The following are instructions working on Ubuntu 18.04. Make adjustments as needed for other systems.

**Please make sure, that you only use root permissions where advised. Otherwise, the installation will fail!**

1. Install the development packages of libjpeg, gettext, zlib, python, npm and the python virtual environment creator by running:

  > `sudo apt install libjpeg-dev python3-dev python3-pip gettext zlib1g-dev git npm nodejs build-essential`

2. Download the Fidus Writer sources to your computer from github by running:

  > `git clone https://github.com/fiduswriter/fiduswriter.git`

3. Enter the fiduswriter folder:

  > `cd fiduswriter/fiduswriter`

4. Install the requirements for running Fidus Writer by typing:

  > `pip3 install -r requirements.txt`

5. Copy the configuration.py-default file to configuration.py:

  > `cp configuration.py-default configuration.py`

6. Make any adjustments you require in configuration.py

7. Initialize the Fidus Writer site by typing:

  > `./manage.py setup`

  This will take a while.

8. Set up an admin user by typing:

  > `./manage.py createsuperuser`

9. Start the Fidus Writer server by typing:

  > `./manage.py runserver`

10. In your browser, navigate to http://localhost:8000/ and log in.

11. Notice that emails sent to the user appear in the console until an SMTP backend is configured in configuration.py.
