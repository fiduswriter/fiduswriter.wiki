**Note: These instructions do not actually work yet. They are work in progress and should work once Fidus Writer 3.7 is launched.**

The following instructions can be used to deploy Fidus Writer. They can also be used if you are developing external plugins for Fidus Writer. They are not the recommended way to install Fidus Writer if you are developing Fidus Writer itself.

1. Install Fidus Writer using snap:

    > sudo snap install fiduswriter

2. Create a Fidus Writer project folder:

    > fiduswriter startproject myproject

3. Enter the "myproject" folder:

    > cd myproject

4. Edit the configuration file in `configuration.py`

4. Initiate the database by running:

    > fiduswriter init

5. Create a superuser by running:

    > fiduswriter createsuperuser

6. Run the server by running:

    > fiduswriter runserver

----

If you want to execute a Fidus Writer command on a Fidus Writer project that is not in the current working dir, you can use the `--pythonpath` option like this:

    > fiduswriter runserver --pythonpath /home/fiduswriter/myproject

If you want to use a configuration file that is called "new_configuration.py" instead of "configuration.py", use the `--settings` option like this:

    > fiduswriter runserver --settings new_configuration
