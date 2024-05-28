# Group-A Recovery Plan

## Overview
This recovery plan follows the 3-2-1 backup strategy and utilizes Rsync across our servers. The plan includes full, differential, and incremental backups to ensure data safety and availability.

### 3-2-1 Backup Strategy:
- **3 Copies of Data:** Original data on servers + two backup copies on the Backup Server.
- **2 Different Media:** Utilizing Rsync on Backup Server as one medium and original data on servers as the other.
- **1 Off-site Backup:** Consider replicating Rsync repository to an off-site location.

## Backup Strategy
- **Full Backup Weekly:** Capture the entire data set once a week.
- **Differential Backup Daily:** Store changes since the last full backup daily.
- **Incremental Backup Hourly:** Store changes since the last backup (full or differential) hourly.

## Storage Retention
- **Weekly Backups:** Retain for 3 months.
- **Daily Backups:** Retain for 1 month.

## Implementation Details
- **Backup Method:** Rsync
- **Backup Location:** Each server will be backed up to a directory on the Backup Server.
- **Retention Periods:**
  - Weekly backups: 3 months
  - Daily backups: 1 month

## Rsync Configuration
- **Encryption:** Use SSH for secure data transfer.
- **Compression:** Utilize compression options in Rsync for efficient storage usage.
- **Automation:** Schedule backups using cron or similar tools.

## Backup Management
- **Testing:** Regularly test backup and recovery procedures.
- **Monitoring:** Monitor backup operations for any issues.
- **Documentation:** Maintain detailed documentation of the backup plan and procedures.

## Integration with OwnCloud
- Set up Rsync to back up OwnCloud data.
- Mount Rsync repository as external storage in OwnCloud for easy access.

## Benefits
- **Efficient Storage:** Rsync offers efficient data transfer and storage.
- **Security:** Encryption ensures data security.
- **Automation:** Automated backups save time and effort.
- **Versioning:** Support for versioning allows for point-in-time recovery.

## Considerations
- **Security and Compliance:** Ensure compliance with relevant security standards.
- **Monitoring and Testing:** Regularly monitor and test backup operations.

## Time to do backups
- **When to Schedule:** Plan backups outside of regular office hours to avoid disrupting server operations.

## What to backup?
All Servers will be backed up completely each week. Below are some important directories that will need special attention as they are critical to the running of our services:

- **Database Server:** Back up the important `/etc/mysql` directory which stores our configuration settings for our MySQL server, along with the `/etc/puppetlabs` directory for Puppet configuration settings.
- **Management Server:** Back up the `/etc/apache2`, `/etc/puppetlabs`, `/etc/nagios3`, and `/etc/nagios-plugins` directories.
- **Application Server:** Back up the `/etc/apache2`, `/etc/puppetlabs`, and `/var/www/owncloud` directories.
- **Backup Server:** Back up the `/etc/puppetlabs` directory.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/35f3f48b-92d8-4bec-8141-87fd14c78f3c)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/9cc327c5-1cd3-4e52-8795-1d0b123b27a3)
