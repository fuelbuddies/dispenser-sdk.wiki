#### install mitmproxy using this command

```
$ sudo apt install pipx
$ sudo pipx ensurepath
$ sudo pipx install mitmproxy
```

#### now for startup create these files

```
$ sudo nano /etc/systemd/system/proxy.service 
[Unit]
Description=Mitmweb Service
After=network.target

[Service]
ExecStart=/usr/local/bin/start_proxy.sh
Restart=always
RestartSec=10
User=root

[Install]
WantedBy=multi-user.target

```


#### and this one 

```
$ sudo nano /usr/local/bin/start_proxy.sh 
#!/bin/bash

# Define the filename format
filename_format="/var/log/mitmproxy/flows_%Y-%m-%d.mitm"

# Ensure the log directory exists
mkdir -p /var/log/mitmproxy

# Start mitmweb with the required options
exec /root/.local/bin/mitmweb --mode reverse:https://graphql.fuelbuddy.ae --web-host [REPLACE_WIREGUARD_IP_HERE] --save-stream-file=$filename_format

```

#### put start_proxy in excutable mode

```
$ sudo chmod +x /usr/local/bin/start_proxy.sh
```


#### now run the following commands

```
$ sudo systemctl deamon-reload
$ sudo systemctl enable proxy.service
$ sudo reboot 
```
