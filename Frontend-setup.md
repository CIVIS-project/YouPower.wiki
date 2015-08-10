### Clone our repository and install the frontend's dependencies

```
git clone https://github.com/CIVIS-project/YouPower/
cd YouPower/frontend
npm install -g bower cordova ionic gulp         # install necessary tools for build
npm install                                     # install build dependencies
bower install                                   # install clientside dependencies
gulp                                            # builds frontend
```

Now the built frontend should be in `YouPower/frontend/www`.

### Nginx configuration

To make it available, we have to configure nginx to try this directory for files
that were not found in the default path, so edit `/etc/nginx/sites-enabled/default`
with your favorite text editor and change the default location's config:

```
try_files $uri $uri/ =404;
```

to:

```
try_files $uri $uri/ @frontend;
```

Now add a `@frontend` block which looks like (change root path according to where
the frontend is installed):

```
location @frontend {
        root /home/rasse/YouPower/frontend/www;
        try_files $uri $uri/ =404;
}
```

So we end up with:

```
...
location / {
        try_files $uri $uri/ @frontend;
}

location @frontend {
        root /home/rasse/YouPower/frontend/www;
        try_files $uri $uri/ =404;
}
...
```

Finally, restart the nginx server to reload the configuration:

```
sudo service nginx restart
```

### Updating the frontend

Run these commands:

```
cd YouPower/frontend
git pull
npm install                                     # install missing build dependencies
bower install                                   # install missing clientside dependencies
gulp                                            # rebuilds frontend
```

Now the frontend should be up to date with latest git master.