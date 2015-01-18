Deploying the Server:

* TODO increase page cache
* TODO Setup rolling logs
* TODO stop using the default nginx config!
* TODO Backups should be sent to S3

See [this Digital Ocean guide for more information](https://www.digitalocean.com/community/tutorials/how-to-deploy-a-meteor-js-application-on-ubuntu-14-04-with-nginx).

```cmd
sudo apt-get install nginx
vi /etc/nginx/sites-available/default
# See the Default section for the content
mkdir /etc/nginx/ssl
chmod 0700 /etc/nginx/ssl
# Put the Cert and Key in /etc/nginx/ssl
nginx -t
nginx -s reload

apt-get install mongodb-server
netstat -ln | grep -E '27017|28017'
vi /etc/cron.d/mongodb-backup
# See the Mongodb section for the content

add-apt-repository ppa:chris-lea/node.js
apt-get update
apt-get install nodejs
adduser --disabled-login discoverwhatrocks

vi /etv/init/discoverwhatrocks.conf
# See the Upstart section for content
```

## Deploying

On local
```
meteor build .
```
Move file to `/home/discoverwhatrocks`
```
cd /home/discoverwhatrocks
tar -zxf Discover-What-Rocks.tar.gz
apt-get install g++ make
cd /home/discoverwhatrocks/bundle/programs/server
npm install
chown discoverwhatrocks:discoverwhatrocks /home/discoverwhatrocks -R
cd /home/discoverwhatrocks/bundle/programs/server/
npm install bcrypt
cp -r /home/discoverwhatrocks/bundle/programs/server/node_modules/bcrypt/ /home/discoverwhatrocks/bundle/programs/server/npm/npm-bcrypt/node_modules/
start discoverwhatrocks
```


## Redeploying

On local
```
meteor build .
```

Move file to `/home/discoverwhatrocks`
```
cd /home/discoverwhatrocks
tar -zxf Discover-What-Rocks.tar.gz
cd bundle/programs/server
npm install
cd ../../..
chown discoverwhatrocks:discoverwhatrocks /home/discoverwhatrocks/ -R
cd /home/discoverwhatrocks/bundle/programs/server/
npm install bcrypt
cp -r /home/discoverwhatrocks/bundle/programs/server/node_modules/bcrypt/ /home/discoverwhatrocks/bundle/programs/server/npm/npm-bcrypt/node_modules/
restart discoverwhatrocks
```

## Default

```
server_tokens off; # stop displaying nginx version

map $http_upgrade $connection_upgrade {
  default upgrade;
  ''      close;
}

# HTTP Server
server {  
    #listen 80 default_server;
    #listen [::]:80 default_server ipv6only=on;

    listen 80;
    listen [::]:80 ipv6only=on;

    server_name www.discoverwhatrocks.com;
    return 301 https://www.discoverwhatrocks.com$request_uri;
}

server {
    listen 80;
    listen [::]:80;
   
    server_name staging.discoverwhatrocks.com;

    location / {
        proxy_pass http://localhost:3000/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $http_host;

        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forward-Proto http;
        proxy_set_header X-Nginx-Proxy true;
    }
}

# HTTPS Server
server {  
    listen 443 ssl spdy;
    server_name www.discoverwhatrocks.com;

    error_log /var/log/nginx/discoverwhatrocks.com.log crit;

    #ssl on;
    ssl_certificate /etc/nginx/ssl/www_discoverwhatrocks_com.crt;
    ssl_certificate_key /etc/nginx/ssl/www_discoverwhatrocks_com.key;
 
    # performance enhancements
    ssl_stapling on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 5m;

    # safety enhancements
    ssl_prefer_server_ciphers on;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2; # don’t use SSLv3 ref: POODLE
    ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:ECDHE-RSA-RC4-SHA:ECDHE-ECDSA-RC4-SHA:RC4-SHA:HIGH:!aNULL:!eNULL:!EXPORT:!DES:!3DES:!MD5:!PSK';

    # config to enable HSTS
    add_header Strict-Transport-Security "max-age=31536000;";

    # pass all requests to meteor

    location / {
        proxy_pass http://localhost:8080/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $http_host;

        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forward-Proto http;
        proxy_set_header X-Nginx-Proxy true;

        proxy_redirect off;
    }
}

```

## Mongodb

```
@daily root mkdir -p /var/backups/mongodb; mongodump --db discoverwhatrocks --out /var/backups/mongodb/$(date +'\%Y-\%m-\%d')
```

## Upstart

```
# upstart service file at /etc/init/discoverwhatrocks.conf
description "Discover What Rocks"
author "Ivan Montiel <idmontie@asu.edu>"

# When to start the service
start on started mongodb and runlevel [2345]

# When to stop the service
stop on shutdown

# Automatically restart process if crashed
respawn
respawn limit 10 5

# we don't use buil-in log because we use a script below
# console log

# drop root proviliges and switch to mymetorapp user
setuid discoverwhatrocks
setgid discoverwhatrocks

script
    export PATH=/opt/local/bin:/opt/local/sbin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
    export NODE_PATH=/usr/lib/nodejs:/usr/lib/node_modules:/usr/share/javascript
    # set to home directory of the user Meteor will be running as
    export PWD=/home/discoverwhatrocks
    export HOME=/home/discoverwhatrocks
    # leave as 127.0.0.1 for security
    export BIND_IP=127.0.0.1
    # the port nginx is proxying requests to
    export PORT=8080
    # this allows Meteor to figure out correct IP address of visitors
    export HTTP_FORWARDED_COUNT=1
    # MongoDB connection string using discoverwhatrocks as database name
    export MONGO_URL=mongodb://127.0.0.1:27017/discoverwhatrocks
    # The domain name as configured previously as server_name in nginx
    export ROOT_URL=https://www.discoverwhatrocks.com
    # optional JSON config - the contents of file specified by passing "--settings" parameter to meteor command in development mode
    #export METEOR_SETTINGS='{ "somesetting": "someval", "public": { "othersetting": "anothervalue" } }'
    # this is optional: http://docs.meteor.com/#email
    # commented out will default to no email being sent
    # you must register with MailGun to have a username and password there
    # export MAIL_URL=smtp://postmaster@mymetorapp.net:password123@smtp.mailgun.org
    # alternatively install "apt-get install default-mta" and uncomment:
    # export MAIL_URL=smtp://localhost
    exec node /home/discoverwhatrocks/bundle/main.js >> /home/discoverwhatrocks/discoverwhatrocks.log
    
end script

```