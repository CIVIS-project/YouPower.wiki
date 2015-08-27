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

# Install dependencies
sudo apt-get install nodejs npm graphicsmagick git mongodb tmux

# Debian installs nodejs in a weird path, let's fix that...
sudo ln -s /usr/bin/nodejs /usr/bin/node

# Here, change users to an unprivileged user, such as 'youpower'

# Clone our repository and install its dependencies
git clone https://github.com/CIVIS-project/YouPower/
cd YouPower
npm install

# Run the backend in tmux, using a local mongodb
tmux new 'MONGO_URL=mongodb://localhost/youpower npm start'
```

The backend is now running inside of a `tmux` session. You can safely close the
ssh connection and the service will continue running in the background.
Alternatively, detach using `ctrl-b`, followed by pressing the `d` key alone.
To reattach, run 'tmux a'.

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

# Start the backend
sudo service youpower restart
```