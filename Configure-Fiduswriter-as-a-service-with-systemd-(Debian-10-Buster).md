As fiduswriter runs in a python instance, the instance needs to be activated before starting the server. This can be done with a script.  

Assuming you installed the different parts in the following directories:
```
- python venv path : /var/www/fiduswriter/venv
- fiduswriter path : /var/www/fiduswriter/html
- start script path: /var/www/fiduswriter/script_run
```

**Now follow the steps below**

1. Create a file which will activate the virtual environment and activate fiduswriter.

/var/www/fiduswriter/script_run

```
source /var/www/fiduswriter/venv/bin/activate
/var/www/fiduswriter/html/manage.py runserver
```

2. make a new file called fiduswriter.service in /lib/systemd/system/

/lib/systemd/system/fiduswriter.service

```
[Unit]
Description=Fiduswriter

[Service]
ExecStart=/bin/bash /var/www/fiduswriter/script_run
 
[Install]
WantedBy=multi-user.target

```

3. Enable service with the following command:
```
(sudo) systemctl enable fiduswriter.service
```
4. Start the service with the following command: 
```
(sudo) systemctl start fiduswriter
```

The service will now automatically start after reboot. 

**Commands below are usefull in this context.**

Show log for service fiduswriter (newest first):
```
(sudo) journalctl -r -u fiduswriter
```
Restart service: 
```
(sudo) systemctl restart fiduswriter
```
Open file for editing (save=ctrl+o)(exit=ctrl+x):
```
(sudo) nano /lib/systemd/system/fiduswriter.service
```
Reload service daemon (for example after editing fiduswriter.service file):
```
(sudo) systemctl daemon-reload
```

