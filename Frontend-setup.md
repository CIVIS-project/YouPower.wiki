### Clone our repository and install the frontend's dependencies

NOTE: it's preferable to do this as a unprivileged user, on the TUD server
we were using user `youpower`. If you're doing a clean install, you can create
the user using `sudo useradd -m youpower` and then change to the user with `sudo
su youpower`. After that you can proceed with installation as follows. Note however
that sudo *will not work* as the `youpower` user, so anything requiring sudo should
be ran with a user that has sudo privileges.

```
cd                                                   # change directory to your home folder
git clone https://github.com/CIVIS-project/YouPower/ # clone the repository
cd ~/YouPower/frontend                               # move into the frontend subdirectory

# NOTE: this next step requires sudo rights. The unprivileged user probably does not have
them, so change to a user with sudo privileges before running this command. Remember to
change directory to the same one as you did in the above step! And remember to switch to
`youpower` user again after doing this step.
sudo npm install -g bower cordova ionic gulp         # install necessary tools for build

npm install                                          # install build dependencies
bower install                                        # install clientside dependencies
gulp                                                 # builds frontend
```

Now the built frontend should be in `~/YouPower/frontend/www`.

Finally, let's create a symlink to `index.html` called `frontend.html`:

```
cd ~/YouPower/frontend/www
ln -s index.html frontend.html
```

This is needed since we already have an `index.html` on the web server, serving a
front page of sorts for our project. We can configure nginx to try our frontend
directory as a fallback for missing files, and this wouldn't work if we have two
`index.html` files!

### nginx configuration

To make the frontend available to users, we have to configure nginx to try this directory for files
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
        root /home/youpower/YouPower/frontend/www;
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
        root /home/youpower/YouPower/frontend/www;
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
sudo su youpower                # change to the correct user
cd ~/YouPower/frontend
git pull
npm install                     # install missing build dependencies
bower install                   # install missing clientside dependencies
gulp                            # rebuilds frontend
```

Now the frontend should be up to date with latest git master.