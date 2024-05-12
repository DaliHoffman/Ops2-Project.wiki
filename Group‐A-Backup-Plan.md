# Group-A Recovery Plan

## Overview
This recovery plan follows the 3-2-1 backup strategy and utilizes Borg Backup across our servers. The plan includes full, differential, and incremental backups to ensure data safety and availability.

### 3-2-1 Backup Strategy:
- **3 Copies of Data:** Original data on servers + two backup copies on the Backup Server.
- **2 Different Media:** Utilizing Borg Backup on Backup Server as one medium and original data on servers as the other.
- **1 Off-site Backup:** Consider replicating Borg repository to an off-site location.

## Backup Strategy
- **Full Backup Weekly:** Capture the entire data set once a week.
- **Differential Backup Daily:** Store changes since the last full backup daily.
- **Incremental Backup Hourly:** Store changes since the last backup (full or differential) hourly.

## Storage Retention
- **Weekly Backups:** Retain for 3 months.
- **Daily Backups:** Retain for 1 month.

## Implementation Details
- **Backup Method:** Borg Backup
- **Backup Location:** Each server will be backed up to a directory on the Backup Server.
- **Retention Periods:**
  - Weekly backups: 3 months
  - Daily backups: 1 month

## Borg Backup Configuration
- **Encryption:** Encrypt backups for data security.
- **Compression:** Utilize compression for efficient storage usage.
- **Automation:** Schedule backups using cron or similar tools.

## Backup Management
- **Testing:** Regularly test backup and recovery procedures.
- **Monitoring:** Monitor backup operations for any issues.
- **Documentation:** Maintain detailed documentation of the backup plan and procedures.

## Integration with OwnCloud
- Set up Borg Backup to back up OwnCloud data.
- Mount Borg repository as external storage in OwnCloud for easy access.

## Benefits
- **Efficient Storage:** Borg Backup offers deduplication and compression.
- **Security:** Encryption ensures data security.
- **Automation:** Automated backups save time and effort.
- **Versioning:** Support for versioning allows for point-in-time recovery.

## Considerations
- **Security and Compliance:** Ensure compliance with relevant security standards.
- **Monitoring and Testing:** Regularly monitor and test backup operations.

## Time to do backups. 
- **When to Schedule:** Planning out of regular office hours as to not disrupt our Servers while they are being used by Staff.

## What to backup?
All Servers will be backed up completely each week. Below are some important directories that will need to have extra care in backing up as they are very important to the running of our services. 
- **Database Server:** The important `/etc/mysql` Directory which stores our configuration settings for our Mysql server will be backed up along with our `/etc/puppetlabs` directory will need a backup of our Puppet configuration settings
- **Management Server:** On our Management Server, we will need backups of our `/etc/apache2`, `/etc/puppetlabs`, `/etc/nagios3` and our `/etc/nagios-plugins` directories.
- **Application Server:** `/etc/apache2`, `/etc/puppetlabs` and `/var/www/owncloud`
- **Backup Server:** `/etc/puppetlabs`

