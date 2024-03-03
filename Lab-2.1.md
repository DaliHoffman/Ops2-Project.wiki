
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/095503af-65cf-4025-b6c0-9e3ba6bb51e3)
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/296b76d1-1c3e-4506-8561-f18613aa97b4)


Notes from Lab 2.1
* Sudo access must be used to check Journal logs of a service. 
* Changing ownership of the .sh file for the service to run correctly


Example Of a unit file: 

```
[Unit]
Description=Hello System Service
After=systemd-user-sessions.service
[Service]
SyslogIdentifier=HelloWorldService
Type=simple
ExecStart=/home/group-a/hi.sh
```

And some memorable commands:

`
systemctl start hi.service
`
Starts the service.

`
systemctl status hi.service
`
Prints a report on the service’s status, including recent journal entries

`
systemctl stop hi.service
`
Stops the service

`
systemctl cat hi.service
`
Prints the services unit file.

`
systemctl enable hi.service
`
Identifies the service to be started automatically on boot.

`
systemctl disable hi.service
`
Removes the service from the list of those started at boot.

`
journalctl -u hi.service -e
`
Show journal entries for the service. -e for newest entry first