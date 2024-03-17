# Creating a puppet module for NTP


Create a standard module structure in the `/etc/puppetlabs/code/modules` directory on your mgmt server.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/528b0f73-a996-43ae-abc4-1ca50910855b)

Create an `init.pp` file in the manifests subdirectory.

**NOTE:LAB Syntax is incorrect. It must be amended to the following to avoid errors. Notification has also been added to notify user when NTP has been checked**

This was found out through consulting the `puppetserver.log` files 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/1366e1fc-0bf9-43b8-aa1d-4d413e1572d7)


![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/d1d490c7-154c-4ba7-9e1e-dc2bbf1c887c)

Retrieve the `ntp.conf.erb` file from the OE2 GitHub repository.
Copy it into the `templates` subdirectory of the `ntp_service` module.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/d72e1910-99a6-4da7-b34d-c0aa95595d09)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/65f8986b-884e-4530-9d84-7018d338c71c)

Add to the `site.pp` file in the `/etc/puppetlabs/code/environments/production/manifests` directory 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/ac5a0d72-83ef-43e3-85ea-ed4f013e2842)

Run on each agent to update the configured settings

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/0b669f4c-8c86-4747-a35c-c3428ed495ed)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/dcf3a3c4-3db0-4bcf-855b-cf927b69b5be)



