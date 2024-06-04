#   *Database Backup Fix*   #

Aim of Task: **Fix current Database Backup Recovery and Backup Process**

#### Step 1: Identify Current issues.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/4194e469-76e7-4483-9436-9d2a7b230e93)

It has been alerted to our System Administrators that our Directory where our backups were being stored had a directory named `db-backup.sql` which has been preventing our backups from taking place effectively.
 
#### Step 2: Fix the issue

After deleting the directory to further improve our data protection standards. The scripts which have been used to backup of Databases have been split into two with one sending to offsite and the other to our Backup-A server. Our `logical_db_backup.sh` has also been corrected to work as intended.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/2c4e30fe-b343-452d-96bd-ad49341bfd7d)


#### Step 3: Test that the new script backs up as intended.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/1a53e2ed-247e-458a-b46b-71057b26f4fe)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/94529d25-53db-48ea-9dc6-99a97c0dfdfa)

#### Step 4: Test that it works correctly

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/62c73fd8-28b4-4fed-a5e4-74e2d115bcf5)



## Troubleshooting:
Changing password on DB to ensure that their are no more incidents on the default root user.
After logging into the database, the password must be changed.

<img width="533" alt="image" src="https://github.com/DaliHoffman/Ops2-Project/assets/90590030/08361b15-fcd2-47e8-aacd-222c16b2e489">



