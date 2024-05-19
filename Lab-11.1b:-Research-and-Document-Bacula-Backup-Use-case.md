## What is Bacula?
Bacula is a enterprise level backup solution that provides a range of programs to manage backup and recovery of data in a network of computers. There are different components that make up Bacula:

**Bacula Director**

The central management component that schedules and coordinates backup, restore, verify, and archive operations. It maintains a catalog of all files backed up and stored.
 
**Bacula Storage Daemon (SD)**

Manages the storage devices where the backup data is written. This can include tape drives, disk-based storage, or cloud storage.

**Bacula File Daemon (FD)**

Installed on the client machines to be backed up. It is responsible for sending data to the Bacula Storage Daemon as directed by the Bacula Director.

**Bacula Catalog**

A database (typically MySQL, PostgreSQL, or SQLite) that stores metadata about the files that have been backed up, including the file names, locations, timestamps, and versions. This information is used to manage and locate files for restoration.

**Bacula Console**

A command-line interface (CLI) or graphical user interface (GUI) used by administrators to control and monitor the Bacula Director and the overall backup process.

## Installation using puppet module

#### Step 1 

`puppet module install puppet-bacula`

#### Example Bacula Director Job Config
`/etc/bacula/bacula-dir.conf`

```python
Job {
  Name = "BackupClient1"
  JobDefs = "DefaultJob"
  FileSet="Full Set"
  Schedule = "WeeklyCycle"
  Client="client1-fd"
  Storage = "FileStorage"
  Pool = "Default"
  Messages = "Standard"
}
```

#### Example Bacula Storage Daemon config

`/etc/bacula/bacula-sd.conf`

```python
Device {
  Name = FileStorage
  MediaType = File
  ArchiveDevice = /bacula/backup
  LabelMedia = yes
  RandomAccess = yes
  AutomaticMount = yes
  RemovableMedia = no
  AlwaysOpen = no
}
```

#### Example File Daemon Config
`/etc/bacula/bacula-fd.conf``

```python
Director {
  Name = bacula-dir
  Password = "password"
}
```

#### Example Bacula puppet manifest file: 
```python
node 'bacula-director' {
  class { 'bacula::director':
    manage_storage   => true,
    manage_client    => true,
    clients          => ['client1.example.com', 'client2.example.com'],
    director_address => 'bacula-director.example.com',
    catalog_db       => 'bacula',
    catalog_user     => 'bacula',
    catalog_password => 'bacula_password',
  }
}

node 'bacula-storage' {
  class { 'bacula::storage':
    director_address => 'bacula-director.example.com',
    storage_address  => 'bacula-storage.example.com',
  }
}

node 'bacula-client' {
  class { 'bacula::client':
    director_address => 'bacula-director.example.com',
  }
}
```

#### Start Bacula Services on all machines

```
sudo systemctl start bacula-dir
sudo systemctl start bacula-sd
sudo systemctl start bacula-fd`
```
#### Using bconsole to interact with the Director
Here we are running the job we made in the Director config
```
bconsole
*run job=BackupClient1
```

## Bacula VS Rysync

* **Centralized Management**

Bacula offers a central management console, the director, to schedule and run backup jobs, while Rsync requires individual jobs or cron scripts


* **Automation and Scheduling**

Bacula has advanced scheduling options with support for full, differential and incremental backups, while Rsync does basic scheduling via cron jobs, lacking native support

* **Catalog and Database**

Bacula maintains a catalog database with metadata about all backed-up files making restores efficient and straightforward. Rsync has no catalog, each backup is separate operation making it hard to track changes.

* **Security** 

Bacula has built-in encryption for data in transit and at rest, along with role based access controls. Rsync uses SSH for secure transfers but lacks advacned security features

* **Reporting and notifications**

Bacula features a comprehensive reporting and notification system for backup job statuses, errors, and statistics. While Rsync has basic logging and email notifications using scripts and cron jobs


* **Error handling and Recovery**

Bacula has robust error handling, retry mechanisms and detailed logs for troubleshooting. Rysync has basic error handling, often requiring manual intervention for issues.


Bacula is better than Rysync in mostly everyway, we should look into implementing a different backup system. 