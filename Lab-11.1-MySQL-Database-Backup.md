# Lab 11.1 MySQL Database Backup

Lab for reference:  
[Lab_11_1__Backing_up.pdf](https://github.com/DaliHoffman/Ops2-Project/files/15370672/Lab_11_1__Backing_up.pdf)

### Aim of the lab:
**Creating a script that logically backs up the MySQL databases on the Database Server**

#### Step 1: Add the script to our `/etc/puppetlabs/code/modules/db_backup/files` directory to handle the backup of our server

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/0a4d69c0-03a9-4ede-ac14-6986a6f0c9da)

#### Step 2: Add the script to our `init.pp` file

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/fafa19b4-84e1-4572-9dbd-2a497cf051d1)

#### Step 3: Add a cron job to run our script once per hour

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/c531fb40-bd58-4252-adae-1147f38699f4)

#### Step 4: Apply the Puppet agent script and test that it is running correctly on our database server

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/fef499de-86f5-4fea-b8d2-9f80c1a1eaea)
