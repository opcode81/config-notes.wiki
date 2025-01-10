# systemctl

Enables/disables/starts/stops service. See [reference documentation](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html).

## List enabled services

    systemctl list-unit-files --state=enabled

## Enabling a service

Makes the service start on system book

    systemctl enable service-name

## Starting and stopping

    systemctl start service-name
    systemctl restart service-name
    systemctl stop service-name

## Disabling a service

```
# Stop and disable the service (prevents it from starting on boot)
sudo systemctl disable service-name

# To also stop the currently running service immediately
sudo systemctl disable --now service-name
```

# Creating a Custom Service

Add a service file, e.g. `/etc/systemd/system/coolgpus.service` with contents like this:

```
[Unit]
Description=Headless GPU Fan Control
After=syslog.target

[Service]
ExecStart=/home/ajones/conda/bin/coolgpus --kill 
Restart=on-failure
RestartSec=5s
ExecStop=/bin/kill -2 $MAINPID
KillMode=none 

[Install]
WantedBy=multi-user.target
```

See [systemd.service reference documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)

Then `enable` and `start` the service:

    systemctl enable coolgpus
    systemctl start coolgpus

# Service Logs (journalctl)

See [usage guide](https://www.loggly.com/ultimate-guide/using-journalctl/)

## Viewing a service's logs

A service is considered a *unit* (hence -u)

    journalctl -u service-name

Following the live logs:

    journalctl -f -u service-name

Viewing the 50 most recent messages only

    journalctl -n 50 -u service-name

Specific time range:

    journalctl -n 50 --since "1 hour ago" -u service-name