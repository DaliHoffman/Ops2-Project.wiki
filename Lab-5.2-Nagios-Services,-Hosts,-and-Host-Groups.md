## Nagios on **Management** Server

**Step 1 - Update config to create hosts**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/fae0965d-236a-405d-87bb-51ffb1563258)
"Located in config.pp"

**Step 2- Apply Module**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/70d327ed-4f46-4540-a0a1-93e1433b9179)

Note puppetlabs-nagios_core module required to recognize nagios_host command 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/570ffbf8-82b5-4435-9b26-483427412113)

After applying module it was noted that the server was not being monitored. correcting the nagios_host name to be the same as the ip in the `\etc\hosts` fixed the error.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/117824ed-c1db-46b3-8b55-f9bfbb65a393)

Create check-host-alive for other modules and apply

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/ceffcd22-61bf-4f4a-ba89-24f1539a8ea3)

Confirm that servers are being monitored

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/0bcd108e-ee66-4b02-b0ee-9c3628d7efe2)

**Note mgmt-a was not working this was because it was monitoring public ip address. Adding the private ip address of the machine to `/etc/hosts` file fixes this error to direct to that machine**



