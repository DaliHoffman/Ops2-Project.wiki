#   *Lab 10.2 Backup Jobs*   #
Lab for reference: 
[Lab_10_2__Backup_Jobs.pdf](https://github.com/DaliHoffman/Ops2-Project/files/15315962/Lab_10_2__Backup_Jobs.pdf)

Aim of lab: Setting up storage server and initiating SSH connections with each of the Servers

#### Step 1: Login to storage Server and create Group-a User and add to Sudo group
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/40ccfdae-0752-4d85-952e-447b12b6c482)

#### Step 2:
Certainly! Here are the instructions specific to the "group-a" team:

markdown
Copy code
1. **Generate SSH Key Pair for Group-a:**
   
   Generate the SSH key pair for the "group-a" team:

   ```bash
   ssh-keygen -t rsa -f ~/.ssh/group-a_id_rsa
Copy Public Key to Central Storage Server for Group-a:

Copy the public key to the central storage server for the "group-a" team:

bash
Copy code
ssh-copy-id -i ~/.ssh/group-a_id_rsa.pub group-a@20.211.153.89

Enter passphrase (if set) for Group-a:

If you set a passphrase during the key generation process, you will be prompted to enter it when copying the key.

vbnet
Copy code
Enter passphrase for key '/home/group-a/.ssh/group-a_id_rsa':
Enter the passphrase and press Enter. no passphrase for us

Test SSH Login for Group-a:

Test SSH login to the central storage server for the "group-a" team:

bash
Copy code
ssh group-a@20.211.153.89
If successful, you should be logged in without being prompted for a password.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/fb5e3343-7792-4ddf-ac63-a2e1e647cbef)

"Repeat on all 4 of our Servers"

#### Step 3: Create Puppet Modules for Backup Jobs

Now, let's create Puppet modules for each server to automate the backup process.

1. **Database Server (`db-a`) Puppet Module:**
   
   - Create a directory structure for the Puppet module:
     ```
     db_backup/
     ├── files/
     │   ├── backup_script_db_a.sh
     │   └── db_backup_cron_job.sh
     └── manifests/
         └── init.pp
     ```

   - Create the necessary scripts and manifest files with appropriate content.

2. **Management Server (`mgmt-a`) Puppet Module:**
   
   - Create a directory structure for the Puppet module:
     ```
     mgmt_backup/
     ├── files/
     │   ├── backup_script_mgmt_a.sh
     │   └── mgmt_backup_cron_job.sh
     └── manifests/
         └── init.pp
     ```

   - Create the necessary scripts and manifest files with appropriate content.

3. **Application Server (`app-a`) Puppet Module:**
   
   - Create a directory structure for the Puppet module:
     ```
     app_backup/
     ├── files/
     │   ├── backup_script_app_a.sh
     │   └── app_backup_cron_job.sh
     └── manifests/
         └── init.pp
     ```

   - Create the necessary scripts and manifest files with appropriate content.

4. **Backup Server (`backup-a`) Puppet Module:**
   
   - Create a directory structure for the Puppet module:
     ```
     backup_backup/
     ├── files/
     │   ├── backup_script_backup_a.sh
     │   └── backup_backup_cron_job.sh
     └── manifests/
         └── init.pp
     ```

   - Create the necessary scripts and manifest files with appropriate content.

#### Step 4: Update the `site.pp` file

In the `site.pp` file, include the newly created Puppet modules for each server. This ensures that the modules are applied to their respective servers.

``puppet
# site.pp

node 'db-a' {
  include db_backup
}

node 'mgmt-a' {
  include mgmt_backup
}

node 'app-a' {
  include app_backup
}

node 'backup-a' {
  include backup_backup
}

`


#### Step 5: Update the contents of the scripts to create backups of the required directories

In the Below example we will be using the DB Server :

backup_script_db_a.sh:

bash
Copy code
#!/bin/bash

# Backup script for Database Server

# Backup /etc/mysql directory
rsync -avz -e "ssh -i /home/group-a/.ssh/group-a_id_rsa" /etc/mysql/ group-a@20.211.153.89:/home/group-a/backup_data/db-a/etc_mysql_backup

# Backup /etc/puppetlabs directory
rsync -avz -e "ssh -i /home/group-a/.ssh/group-a_id_rsa" /etc/puppetlabs/ group-a@20.211.153.89:/home/group-a/backup_data/db-a/etc_puppetlabs_backup
db_backup_cron_job.sh:

bash
Copy code
#!/bin/bash

# Cron job to run backup_script_db_a.sh every 6 hours

echo "0 */6 * * * root /bin/bash /usr/local/bin/backup_script_db_a.sh" > /etc/cron.d/db_backup_cron_job
manifests/init.pp:

puppet
Copy code
class db_backup {
  file { '/usr/local/bin/backup_script_db_a.sh':
    ensure => file,
    source => 'puppet:///modules/db_backup/backup_script_db_a.sh',
    mode   => '0755',
    owner  => 'root',
    group  => 'root',
  }

  file { '/etc/cron.d/db_backup_cron_job':
    ensure  => file,
    source  => 'puppet:///modules/db_backup/db_backup_cron_job.sh',
    mode    => '0644',
    owner   => 'root',
    group   => 'root',
    require => File['/usr/local/bin/backup_script_db_a.sh'],
  }
}

### Step 6: Test the Puppet Modules
After updating the site.pp file, run a Puppet agent on each server to apply the changes and ensure that the backup scripts are set up correctly.

bash
Copy code
sudo puppet agent -t

### Step 8: Run Locally to ensure ssh is running correctly 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/04ea15fa-6dc3-44ef-96e4-40371e082fe7)

#### Step 7:: Verify Backup Jobs
Check the central storage server to verify that the backup data is being transferred correctly from each server. You should find the backup directories organized as per the specified paths.


## Troubleshooting:

On the storage Server it is noted that public key authentication has not yet been enabled. to fix this make the changes in the `/etc/ssh/sshd_config``
file
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/6e6b95dd-7dda-4156-b5ed-9428d626dbeb)
to this to enable passwordless ssh connection 
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/0b526744-c6a0-488f-ba26-abf290c949c0)
