#   *#927: Create a Nagios Check to Monitor SSH Logs*   #

Ticket for reference: [**Link to Ticket**](https://rttest.ict.op.ac.nz/Ticket/Display.html?id=927)

**Aim of lab:** Create a custom script for checking SSH login attempts to our Management Server

#### Step 1: Create a script which will check and notify for SSH login attempts of 10 per 5 minutes, and send a notification if it is exceeded

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/b6fcdf37-3038-457b-aff0-4b116817a902)

"To be placed in the `/usr/lib/nagios/plugins` directory"

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/7d3821b2-c706-44a3-93cc-84052a1a71d2)

"Ensure that the script is executable"

#### Step 2: Create a puppet module to install the Nagios SSH checks onto the puppet

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/ba225d1b-aba6-4d52-8a12-e89a9410d91c)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/3ecb122a-f132-4034-a8e1-ce04a88c6666)

"Following our standard module creation hierarchy"

#### Step 3: Add to our puppet service file in our Nagios puppet module to apply to our Management Server

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/88c4497c-920c-4108-959e-a8d9dc70700a)

#### Step 4: Apply to our Nagios server and run `sudo puppet agent --test` to apply the changes

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/0b8cecd1-3d32-43b9-8ddc-57971a773d00)

#### Step 5: Restart our Nagios and NRPE service on our Management Server. Then test that the service is running as intended.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/ed202de1-dc5e-4fdc-b0fa-5e78cad8d2fd)

## Troubleshooting:
Puppet not working as intended on initial login. 
Note: permissions need to be changed on the `/etc/puppetlabs/puppet` directory before the server can start again

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/099a7aff-0abc-4f2e-a353-6c5dc01cec26)

"Before"

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/4df212f7-6b59-4c83-9ee8-cf1ad66a425b)

"After"

SSL errors on our puppet agents have been giving an ssl certificate error. After some investigation it is noted that the `/etc/puppetlabs/puppet/ssl` directory is missing important files. A backup of this directory is to be conducted to fix this.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/b291d745-cd7c-401d-8d66-28d18b863659)

"Management"

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/45a46fc7-88d1-4d99-9e1f-95c336ee5fcc)

"Backup"

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/971dc535-b32c-426a-9f3e-d625b216e515)

"Delete all of the current ssl certificates on each puppet agent" 
Reinitiate the SSL relationship 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/6821a4c4-61a7-49cd-951b-75b1f8f57013)

"Sign each of the certificates on the Management Server"

**Steps to Fix SSL Errors**

* Delete all of the current SSL certificates on each Puppet agent

* Reinitiate the SSL relationship

* Sign each of the certificates on the Management Server


