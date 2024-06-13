# Restore Management server:
In home ~:
./restore.sh

If not found make the file: **restore.sh**

```console
#!/bin/bash

# Define SSH options
SSH_OPTIONS="ssh -i /home/group-a/.ssh/group-a_id_rsa"

# Restore /etc/apache2 directory
sudo rsync -av --delete -e "$SSH_OPTIONS" group-a@20.211.153.89:/home/group-a/backup_data/mgmt-a/etc_apache2_backup/ /etc/apache2/

# Restore /etc/puppetlabs directory
sudo rsync -av --delete -e "$SSH_OPTIONS" group-a@20.211.153.89:/home/group-a/backup_data/mgmt-a/etc_puppetlabs_backup/ /etc/puppetlabs/

# Restore /etc/nagios3 directory
sudo rsync -av --delete -e "$SSH_OPTIONS" group-a@20.211.153.89:/home/group-a/backup_data/mgmt-a/etc_nagios3_backup/ /etc/nagios3/

# Restore /etc/nagios-plugins directory
sudo rsync -av --delete -e "$SSH_OPTIONS" group-a@20.211.153.89:/home/group-a/backup_data/mgmt-a/etc_nagios_plugins_backup/ /etc/nagios-plugins/


```


# Restore backup server

In home ~:
./restore.sh

If not found make the file: **restore.sh**

```console
#!/bin/bash

# Define SSH options
SSH_OPTIONS="ssh -i /home/group-a/.ssh/group-a_id_rsa"

# Restore /etc/puppetlabs directory
sudo rsync -av --delete -e "$SSH_OPTIONS" group-a@20.211.153.89:/home/group-a/backup_data/backup-a/etc_puppetlabs_backup/ /etc/puppetlabs/

```

# Restore Database server:
In home ~:
./restore.sh

If not found make the file: **restore.sh**

```
#!/bin/bash

# Restore script for Database Server

# Define SSH options
SSH_OPTIONS="-i /home/group-a/.ssh/group-a_id_rsa"

# Restore /etc/mysql directory
sudo rsync -av --delete -e "ssh $SSH_OPTIONS" group-a@20.211.153.89:/home/group-a/backup_data/db-a/etc_mysql_backup/ /etc/mysql/

# Restore /etc/puppetlabs directory
sudo rsync -av --delete -e "ssh $SSH_OPTIONS" group-a@20.211.153.89:/home/group-a/backup_data/db-a/etc_puppetlabs_backup/ /etc/puppetlabs/

# Restore db-backup.sql file
sudo rsync -av --delete -e "ssh $SSH_OPTIONS" group-a@20.211.153.89:/home/group-a/db-backup.sql /home/group-a/

# Restore files-backup.tar.gz file
sudo rsync -av --delete -e "ssh $SSH_OPTIONS" group-a@20.211.153.89:/home/group-a/files-backup.tar.gz /home/group-a/


```

# Restore Application server:
In home ~:
./restore.sh

If not found make the file: **restore.sh**
```console
#!/bin/bash

# Restore script for Application Server

# Define SSH options
SSH_OPTIONS="-i /home/group-a/.ssh/group-a_id_rsa"

# Restore /etc/apache2 directory
sudo rsync -av --delete -e "ssh $SSH_OPTIONS" group-a@backup-a:/home/group-a/backup_data/app-a/etc_apache2_backup/ /etc/apache2/

# Restore /etc/puppetlabs directory
sudo rsync -av --delete -e "ssh $SSH_OPTIONS" group-a@backup-a:/home/group-a/backup_data/app-a/etc_puppetlabs_backup/ /etc/puppetlabs/

# Restore /var/www/owncloud directory
sudo rsync -av --delete -e "ssh $SSH_OPTIONS" group-a@backup-a:/home/group-a/backup_data/app-a/var_www_owncloud_backup/ /var/www/owncloud/

# Restore Our backup Database to our Database Server
sudo rsync -av --delete -e "ssh $SSH_OPTIONS" group-a@backup-a:/home/group-a/backup_data/db-backupssql/"CHOOSEAPPROPRIATETIMESTAMP"db-backup.sql /home/group-a/datarecovery/db-backup.sql

mysql -u oc_admin1 -p owncloud < /home/group-a/datarecovery/db-backup.sql


```




