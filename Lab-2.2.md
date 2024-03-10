# Hostname change for Servers

## Each Server has been renamed in the following way.

`sudo hostnamectl set-hostname backup-a`

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/2a59f4cd-e9c5-43b6-b513-dd9bab093a61)

## The following results

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/f332d289-20ec-46db-84b2-10bcebe1c5c8)

# Installing Puppet Master and Puppet Slave

** Step 1: Configure /etc/hosts file with puppet master on both the agent and puppet master **

` 10.2.0.4 mgmt-a `

** Step 2: Install puppet server on Puppet Master **

` $ wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
$ sudo dpkg -i puppet6-release-bionic.deb
$ sudo apt update `

` sudo apt-get install puppetserver `

** Step 3: Generate a root and intermediate signing CA for Puppet Server **

` puppetserver ca setup `

** Step 4: Start the Puppet Server service **

`sudo systemctl start puppetserver`

** Step 5: Adjust bash to use puppet server by recognizing absolute path **

` export PATH="/opt/puppetlabs/server/apps/puppetserver/bin:$PATH" `
` source ~/.bashrc `

** Step 5: Adjust memory allocation that puppet server uses on mgmt-a  **

in the `/etc/default/puppetserver ` file change the line `  JAVA_ARGS="- Xms2g -Xmx2g" ` to  `JAVA_ARGS="-Xms512m -Xmx512m"`


