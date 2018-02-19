This page describes how to start and stop the Alkalarm services.

## Installed Services

For each component there is a startup script installed under /etc/init.d/. Additionally a service file for Systemd is installed under /etc/systemd/system.

Following three startup scripts are installed (for a complete installation):

`/etc/init.d/alkalarm` : used to start the alarm system

`/etc/init.d/alkalarm-webserver`: used to start the webinterface
All scripts support the default service command: start, stop, restart, status

## First Start

After a new install you should start the manager and webinterface first. You will have to do some configuration before you can start the worker.

To start the two service enter the following commands:

`systemctl start alkalarm`

`systemctl start alkalarm-webserver`
