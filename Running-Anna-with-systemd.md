## Create file

Create the following text file and copy it to:
`/etc/systemd/system/anna.service`

```bash
[Unit]
Description=anna
After=network.target
Wants=mariadb.service

[Service]
User=nobody
Environment=NODE_ENV=production
Environment=HUE_TOKEN=TOKEN
Environment=HUE_IP=IP
Environment=PORT=8181
Environment=DATABASE_HOST=localhost
Environment=DATABASE_USER=anna
Environment=DATABASE_PASSWORD=PASSOWRD
Environment=DATABASE_NAME=anna
WorkingDirectory=/home/pi/
ExecStart=/home/pi/anna
Restart=always
RestartSec=2000ms
StartLimitInterval=0

[Install]
WantedBy=multi-user.target
```

Now that the unit file is created and is in the correct location on your system, we need to tell systemd to reload its config to pick up the new unit file, then enable and start the service:

```
$ systemctl daemon-reload
$ systemctl enable anna
$ systemctl start anna
```

## Logging
`journalctl -u anna -f`

`journalctl -u anna`


Source: [Running Node.js on Linux with systemd](https://blog.codeship.com/running-node-js-linux-systemd/)