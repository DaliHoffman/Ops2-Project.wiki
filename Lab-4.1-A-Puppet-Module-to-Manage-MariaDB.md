# Lab 4.1

## Introduction

In this lab we will build a more complex module to manage our database server software. This module will use a collection
of related classes. We’ve used classes already, but you may not have paid much attention to them. Note that this lab is
based on an example from Pro Puppet by James Turnbull. In this module, we will handle not just the installation and
configuration of a service, but also pre-installation tasks, operation, and ongoing maintenance of the service.

** Today we will need access to our DB Server and our MGMT Server **

## Module set up 

** MGMT Server **

Create a standard module structure with the following files and directories in the `/etc/puppetlabs/code/modules`
directory of your puppetmaster.

`mariadb`
`mariadb/files/50-server.cnf`
`mariadb/manifests/init.pp`
`mariadb/manifests/install.pp`
`mariadb/manifests/config.pp`
`mariadb/manifests/service.pp`
`mariadb/templates`

## Creating the class files in the manifests directory

### mariadb::install

`class mariadb::install {`
    `package { "mariadb-server":`
        `ensure => present,`
        `require => User["mysql"],`
    `}`
    
    `user { "mysql":`
        `ensure  => present,`
        `comment => "MariaDB user",`
        `gid     => "mysql",`
        `shell   => "/bin/false",`
        `require => Group["mysql"],`
    `}`

    `group { "mysql":`
        `ensure => present,`
    `}`
`}`


### Mariadb::config

`class mariadb::config {`
    `file { "/etc/mysql/mariadb.conf.d/50-server.cnf":`
        `ensure  => present,`
        `source  => "puppet:///modules/mariadb/50-server.cnf",`
        `mode    => "0444",`
        `owner   => "root",`
        `group   => "root",`
        `require => Class["mariadb::install"],`
        `notify  => Class["mariadb::service"],`
    `}`
`}`

### Mariadb::service

`class mariadb::service {`
    `service { "mysql":`
        `ensure     => running,`
        `hasstatus  => true,`
        `hasrestart => true,`
        `enable     => true,`
        `require    => Class["mariadb::config"],`
    `}`
`}`


### init.pp file

`class mariadb {`
    `include mariadb::install`
    `include mariadb::config`
    `include mariadb::service`
`}`


### Note this is how the files should be created. Ensure files are created in the correct directory.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/a7008d43-3c06-4ba6-b79c-c60b59c7fdab)


### Add to your `sites.pp` file in the `/etc/puppetlabs/code/environments/production/manifests` directory

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/060ec011-5ba5-469f-8fe1-8d68b5b05f3a)


### Run `sudo puppet agent --test` on the database server to apply the changes.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/70eaf4ba-90a6-4cb0-899c-36f8cbe27316)




