To add a logo of your organization or company to the login pages of your Fidus Writer instance, do the following:

1. Create a folder for the type of image file that you logo is inside of `/var/snap/fiduswriter/current/static-libs/` and move the logo there as root. For example, if your logo's filename is `branding_logo.png` and it is placed in the folder you are currently in, do this:

```
sudo mkdir /var/snap/fiduswriter/current/static-libs/png && sudo mv branding_logo.png /var/snap/fiduswriter/current/static-libs/png/
```

2. Open the Fidus Writer configuration by writing:

```
sudo fiduswriter.configure
```

3. At the end of the configuration file, specify where inside the static folder the logo can be found as `BRANDING_LOGO`. In the above example, you would add it like this:

```
BRANDING_LOGO = "png/branding_logo.png"
```