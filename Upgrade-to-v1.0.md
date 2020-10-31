# **Don't do this yet.**

# Before start

Backup your system. Use the backup file option.

# Process

In order to upgrade to the stable version of Homeware you must change some things. 

## Move the installation

`sudo mv /home/pi/Homeware-LAN /usr/share/Homeware-LAN`

`sudo chmod -R 777 /usr/share/Homeware-LAN`

`cd /usr/share/Homeware-LAN`


## Install the new services

`sudo cp configuration_templates/homeware.service /lib/systemd/system/`

`sudo cp configuration_templates/homewareMQTT.service /lib/systemd/system/`

`sudo cp configuration_templates/homewareTasks.service /lib/systemd/system/`

`sudo cp configuration_templates/homewareRedis.service /lib/systemd/system/`


## Enable the services

`sudo systemctl enable homewareMQTT`

`sudo systemctl enable homewareTasks`

`sudo systemctl enable homewareRedis`

`sudo systemctl enable homeware`


## Reload the daemon

`sudo systemctl daemon-reload`


## Start the services

`sudo systemctl restart homewareMQTT`

`sudo systemctl restart homewareTasks`

`sudo systemctl restart homewareRedis`

`sudo systemctl restart homeware`


## Delete the cron jobs

Run: `sudo crontab -e` and delete the following lines:

@reboot sudo systemctl start homeware

@reboot sudo systemctl start homewareMQTT

@reboot sudo systemctl start homewareTask

@reboot sudo systemctl start homewareRedis


## Configure NGINX

Open the NGINX configuration

`sudo nano /etc/nginx/sites-enabled/default`

Change:

```
location / {
    proxy_pass http://127.0.0.1:5001;
 }
```

for:

```
location / {
        root /usr/share/Homeware-LAN/web/build/;
        try_files $uri /index.html;
}

location /api {
        include proxy_params;
        proxy_pass http://127.0.0.1:5001;
}

location /test {
        include proxy_params;
        proxy_pass http://127.0.0.1:5001;
}

location /files {
        include proxy_params;
        proxy_pass http://127.0.0.1:5001;
}

location /auth {
        include proxy_params;
        proxy_pass http://127.0.0.1:5001;
}

location /token {
        include proxy_params;
        proxy_pass http://127.0.0.1:5001;
}

location /smarthome {
        include proxy_params;
        proxy_pass http://127.0.0.1:5001;
}
```
Restart Nginx

`sudo systemctl restart nginx`