# Hostname change for Servers

## Each Server has been renamed in the following way.

`sudo hostnamectl set-hostname backup-a`

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/2a59f4cd-e9c5-43b6-b513-dd9bab093a61)

## The following results

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/f332d289-20ec-46db-84b2-10bcebe1c5c8)

# Installing Puppet Master and Puppet Slave

**Step 1: Configure /etc/hosts file with puppet master on both the agent and puppet master**

` 10.2.0.4 mgmt-a `

**Step 2: Install puppet server on Puppet Master**

`$ wget https://apt.puppetlabs.com/puppet6-release-bionic.deb`
`$ sudo dpkg -i puppet6-release-bionic.deb`
`$ sudo apt update `

` sudo apt-get install puppetserver `

**Step 3: Generate a root and intermediate signing CA for Puppet Server**

` puppetserver ca setup `

**Step 4: Start the Puppet Server service**

`sudo systemctl start puppetserver`

**Step 5: Adjust bash to use puppet server by recognizing absolute path**

` export PATH="/opt/puppetlabs/server/apps/puppetserver/bin:$PATH" `
` source ~/.bashrc `

**Also change the visudo file on each agent machine to use sudo puppet agent without having to use absolute path**

**Original line in the Visudo file**

Defaults        `secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"`

**Change to**
Defaults        
`secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:/opt/puppetlabs/puppet/bin"`


**Step 6: Adjust memory allocation that puppet server uses on mgmt-a**

in the `/etc/default/puppetserver ` file change the line `  JAVA_ARGS="- Xms2g -Xmx2g" ` to  `JAVA_ARGS="-Xms512m -Xmx512m"`

**Step 7: Configure Puppet Master**

Update /etc/puppet/puppet.conf and add the dns_alt_names line to the section [main]

`[server]`
`dns_alt_names = mgmt-a,mgmt-a.foo.org.nz,puppetmaster, puppet`
`vardir = /opt/puppetlabs/server/data/puppetserver`
`logdir = /var/log/puppetlabs/puppetserver`
`rundir = /var/run/puppetlabs/puppetserver`
`pidfile = /var/run/puppetlabs/puppetserver/puppetserver.pid`
`codedir = /etc/puppetlabs/code`

`[main]`
`certname = mgmt-a.foo.org.nz`
`server = mgmt-a`
`runinterval = 1h`
`strict_variables = true`
`

Start Puppet server and enable it to start on boot time with the following command:
` $ sudo systemctl start puppetserver`

`$ sudo systemctl enable puppetserver `

**Step 8: Install Puppet agent**

On agent nodes use this command to install Puppet

` $ wget https://apt.puppetlabs.com/puppet6-release-bionic.deb`
`$ sudo dpkg -i puppet6-release-bionic.deb`
`$ sudo apt update`

`$ sudo apt-get install puppet-agent `

**NOTE: Repeat same step with referencing absolute path to bash for ease of use**

Start the puppet service:
` sudo /opt/puppetlabs/bin/puppet resource service puppet ensure=running enable=true `

**Step 9: Configure Puppet agent**
  Add `10/2/0/4 mgmt-a` to the ` /etc/hosts ` file

Add the server value and other required vairables to the [main] section of the node's ` /etc/puppet/puppet.conf ` 

`[main]`
`ssldir = /var/lib/puppet/ssl`
`server = mgmt-a`
`certname= db-cert.foo.org.nz`

`[master]`
`vardir = /var/lib/puppet`
`cadir  = /var/lib/puppet/ssl/ca`
`dns_alt_names = puppet`

Restart the Puppet service:
`$ sudo systemctl start puppet`
`$ sudo systemctl enable puppet`

**Step 10: Sign certificates on the certificate authority (CA) master**

On the Puppet master:

Run ` sudo /opt/puppetlabs/bin/puppetserver ca list ` to see any outstanding requests.

Run ` sudo /opt/puppetlabs/bin/puppetserver ca sign ` <NAME> to sign a request.


**Step 11: Test server/agent relationship has been established**

![MicrosoftTeams-image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/5bfc0343-fce2-4b2a-bbe3-efb82a6c5e67)

**Step 12: Test pinging between host names has been configured**

<img width="455" alt="ping" src="https://github.com/DaliHoffman/Ops2-Project/assets/90590030/d1f63cd2-eaa5-42a5-b9ab-130322c82ef6">


