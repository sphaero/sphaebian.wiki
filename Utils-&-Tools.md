# Auto update

`apt install cron-apt`

to enable automatic upgrade:

```
echo "upgrade -y" > /etc/cron-apt/action.d/5-upgrade
```
on Ubuntu you might want to install 'unattended-upgrades' and uncomment the 
`// "${distro_id}:${distro_codename}-updates";` line in /etc/apt/apt.conf.d/50unattended-upgrades

# Synthing

`apt install syncthing`

In Debian stretch an old systemd service file is packaged. So we're not using that one. Instead follow instructions from [synthing docs](https://docs.syncthing.net/users/autostart.html). 

Create the systemd unit file: /etc/systemd/system/syncthing@.service:
```
[Unit]
Description=Syncthing - Open Source Continuous File Synchronization for %I
Documentation=man:syncthing(1)
After=network.target
Wants=syncthing-inotify@.service

[Service]
User=%i
ExecStart=/usr/bin/syncthing -no-browser -no-restart -logflags=0
Restart=on-failure
SuccessExitStatus=3 4
RestartForceExitStatus=3 4

[Install]
WantedBy=multi-user.target
```
Enable the service for user 'myuser':

```
systemctl enable syncthing@myuser.service
systemctl start syncthing@myuser.service
```