**Step 1- Create the appropriate files according to the Lab 4.1 Maria DB Lab structure**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/af5a697d-811c-497d-93fa-ad29dbf901d4)

**Step 2- Create a sample Nagios file**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/f6a64cc9-6c61-4118-8956-0c7e4efc55b1)

**Step 3 - Create appropriate manifest files to be used in the Nagios configuration for Puppet**

config.pp

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/df13624f-204a-4b14-8cfc-0e6fd532e6c3)

init.pp

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/c2d88964-fefb-4542-b0c5-fa7962883b4a)

install.pp

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/201faaa2-962b-4d70-98f1-0f62c890f718)

nagios_host.pp

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/c7f81bf5-0481-481f-a053-aa47fbf51d32)

service.pp

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/8479d1ae-c5ef-498a-ac22-4fe585a56f77)

nnagios template file

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/d3fff95b-e08b-4516-910c-06472c6e4bae)

**Step 4 - Add "includes" statement to desired server (mgmt-a)**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/c36d5940-0ea8-4566-be73-f514f3f798d6)

**Step 5 - Apply changes **

**Run `sudo puppet agent --test` to apply changes**

**Step 6- confirm server is running correctly** 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/f6d173e1-8741-415c-a415-e26743a34292)

**NOTE- Server is not running correctly, time to start the troubleshooting process

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/28f72306-c0f1-4a20-ae4c-c74f04a73508)

The nagios server was confirmed to be working through accessing the cgi-bin directly

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/c241f195-b359-4279-b595-48abf23ee2a3)

The error %3C?php%20echo%20$corewindow;?%3E was not found 404 error. 

After some research it was noted that php was not enabled on the server 

Following this link 

https://stackoverflow.com/questions/74741179/ubuntu-18-4-how-to-get-php-7-2-to-work-with-apache-2

it was noted that php was installed but not correctly. The below package needed to be purged then installed again.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/fad37726-f78a-484b-98cc-d0a65447756c)

`main.php` was found to be running correctly, but the `side.php` was still not running correctly making the server unusable.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/d3fdb87c-6d49-4beb-bffd-fd09c03ae601)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/0914850d-6ca9-49b2-bd06-54a066af05a9)

To confirm whether php was functioning correctly throughout the website a simple php script is created and placed in the `/var/www/html/` along with a simple html file to check persistently the status of apache.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/9b1af3bb-817a-4053-b204-25807e92eb67)

Its confirmed php is now working correctly

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/9be2c46f-8713-4c5b-8f29-5ccb6b1c6e04)

After assessing the `side.php` file its noted that it includes from `utils.inc.php` file. Debugging has been added to check whether it is being included correctly.  

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/dad3e9a7-7f0a-463c-8278-cfe801ad3068)

It was noted that it was not being included correctly. The source of the php not being rendered correctly has been found. A variable `$cfg` has been assigned but not read correctly resulting in the error. If the variable is expressly assigned the php script will render but not function. After changing all permissions to guarantee it was not the issue, the file was still not working as intended. 

All Nagios and Apache was purged from the machine. NOTE this is the last resort and not recommended in a production environment. 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/c9a57b55-a77e-45aa-855a-a4be5f68fa52)

The puppet agent was run again, and the php not being installed issue happened again. But after following the instructions to get the php up and running it is confirmed to be working as intended with the `utils.inc.php` importing as required 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/cab2690c-cdf1-49ef-86a4-666c20eb27b9)























