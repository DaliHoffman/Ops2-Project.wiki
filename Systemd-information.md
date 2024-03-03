# Systemd


## Overview on systemd
 
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/756c1188-d580-4cbd-8ab7-18dbf388f953)


**Creating and running a service** 
First in the process we create a .sh file containing the commands that we would like to execute for the designated service. 
Example
#!/bin/bash
while $(sleep 30);
do
echo "Hello, systemd world"
done
Following that, the next step is creating a .service file located in the `/etc/system/system` directory 
We must chmod the file to ensure the systemctl service can execute the file
`sudo chmod 755 /home/hello.sh`

Example
[Unit]
Description=Hello world service
After=systemd-user-sessions.service
[Service]
SyslogIdentifier=HelloWorldService
Type=simple
ExecStart=/home/<your home dir>/hello.sh


Systemctl is important in managing the services run through system. The following commands will be essential in managing these services.
Important commands
* systemctl start [name.service]
*  systemctl stop [name.service]
*  systemctl restart [name.service]
*  systemctl reload [name.service]
*  systemctl status [name.service]
*  systemctl is-active [name.service]
*  systemctl list-units --type service --all
*  sudo journalctl -u "Filename" -e

Note: If the .service file is changed. Then the command `sudo systemctl daemon-reload` command
