1. Install fidus writer Snap.

2. Copy most settings. Leave out database settings. Also leave out 2FA for now.

3. Install any extra plugins manually

4. Copy media folder like this:

```
cd  /home/fiduswriter
cp -a media /var/snap/fiduswriter/current/
```

5. Dump the old database like this:

```
mysqldump --no-tablespaces -u fiduswriter fiduswriter --password > export.sql
```

6. Load the database dump like this:

```
sudo fiduswriter.mysql-client fiduswriter < export.sql
```

7. Set NGINX to proxy to port 4386. Change the alias setting for `/static/` to `alias /var/snap/fiduswriter/current/static-collected/;`.