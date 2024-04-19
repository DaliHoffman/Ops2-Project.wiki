# Lab 7.2 Nagios Notifications

### Below is the initial lab for reference

[Lab7_2_Nagios_Slack_Alerts (1).pdf](https://github.com/DaliHoffman/Ops2-Project/files/15031610/Lab7_2_Nagios_Slack_Alerts.1.pdf)

### Step 1 - Install Slack on Mobile App

This was done in the first week for both members of Group-A system admin team

### Step 2 - Set up the Slack Plugin for Nagios

**In this instance, we will edit the `/etc/puppetlabs/code/modules/nagios/manifests/install.pp` file to include the required packages `libwww-perl libcrypt-ssleay-perl` packages

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/aefb5d16-1c01-419f-b0ac-1457ff7b5194)


**Download the nagios.pl file and ensure the token and domain are the same as required**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/af21a7c3-421e-4c04-a089-634069d1eb7e)

Edit Commands file to include the appropriate notify slack commands and place in the `/etc/puppetlabs/code/modules/nagios/files` directory

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/1842b29e-51e2-4a29-8078-f935db0f6467)

Edit `:/etc/puppetlabs/code/modules/nagios/manifests/config.pp` file to include the correct `commands.cfg` file

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/436a502c-2f55-4938-89ed-4f767d8a287d)

Ensure Slack Contact and contact group are created in our `config.pp` file 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/5d62c747-609f-4fe7-94aa-e786fa2ef8fd)

Apply module to Management Server and test by stopping a Service to test Slack notifications are running correctly 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/990968a0-760c-413c-b813-d4ef1ece3431)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/ffc38cad-327e-4143-a04b-328b88929287)







