# Backend setup

## Setting up nginx as a reverse proxy for the backend

```sh
# <ssh to the box>

# We'll use nginx instead of apache
sudo apt-get remove apache2

sudo apt-get install nginx
```

Next we have to add the reverse proxy rule, on Debian/Ubuntu we edit
`/etc/nginx/sites-enabled/default` with our favorite editor and add the
following `location` block under the default `location / { ... }` block:

```
location /api {
        proxy_pass      http://localhost:3000;
}
```

This will proxy any requests beginning with `http://civis.tbm.tudelft.nl/api`
to the backend service running at port `3000`. A similar block can be added
for location `/apidoc` if you want to expose the API documentation to the public.

Also, to restore the same page that apache used to serve, change the `root` line
in `/etc/nginx/sites-enabled/default` to the following:
```
root /var/www/html;
```

Finally, restart the `nginx` service to make all changes take effect using:
```
sudo service nginx restart
```

Now `nginx` should be all set to show a default page, and to proxy API requests
to the backend.

## Setting up the youpower backend

```sh
# <ssh to the box>

# Install system-wide dependencies
sudo apt-get install nodejs npm graphicsmagick git mongodb tmux

# Debian installs nodejs in a weird path, let's fix that...
sudo ln -s /usr/bin/nodejs /usr/bin/node
```

NOTE: it's preferable to do the next steps as a unprivileged user, on the TUD server we were using user youpower. If you're doing a clean install, you can create the user using `sudo useradd -m youpower` and then change to the user with `sudo su youpower`. After that you can proceed with installation as follows.

```sh
# Change to the unprivileged user
sudo su youpower

# Move to the home directory
cd

# Clone our repository and install its dependencies
git clone https://github.com/CIVIS-project/YouPower/
cd ~/YouPower
npm install

# Test running the backend, if everything works it should stay running:
npm start
```

The next step is running the backend as a Ubuntu upstart service, so create
a file as such into /etc/init/youpower.conf:

```upstart
description "YouPower backend"
author "CIVIS Project"

# When to start the service
start on runlevel [2345]

# When to stop the service
stop on runlevel [016]

# run as unprivileged user
setuid youpower

env HOME=/home/youpower
env FACEBOOK_APP_ID=<replaceme>
env FACEBOOK_APP_SECRET=<replaceme>
env FACEBOOK_CALLBACK_URL=https://app.civisproject.eu

# Automatically restart process if crashed
respawn

# Start the process
exec /usr/bin/nodejs /home/youpower/YouPower/backend/app.js
```

Starting the backend should now be a matter of:

```
sudo service youpower start
```

## Optional: API documentation

If you want the backend to serve apidocs, you have to generate them:
```sh
# Change to the unprivileged user
sudo su youpower

# Move to the correct directory
cd ~/YouPower

# Generate the apidocs
gulp apidoc
```

## Updating a running instance

```sh
# <ssh to the box>

# Change to the youpower user
sudo su youpower

# Make sure you are in the correct directory
cd ~/YouPower

# Update to latest master
git pull

# Update the apidocs
gulp apidoc

# Restart the backend
sudo service youpower restart
```

NOTE: if the backend doesn't start, you can find the upstart logs
useful for debugging in:

```
sudo tail -n30 /var/log/upstart/youpower.log
```