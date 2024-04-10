**Step-1 : Set up a puppet module structure on the Management server to install the `NRPE-server` for remote code execution**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/a9f2a91a-9ba9-4116-990b-844f9d05e2de)


**Step-2 : Create appropriate files in the files, manifests and templates directories**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/208402b8-8b52-4694-b6d1-5872738d25c2)

"Sample nrpe.cfg for our nrpe hosts**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/3f22b51e-133b-494a-8762-eb25a11b54f1)

"Appropriate files in our `manifests` directory following our normal procedure when creating our modules"

**Step-3 : update nrpe.cfg to have the correct `allowed_hosts` address and command which will be executed remotely**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/aeba0f2c-03f6-49a4-8aa5-e170c8d5e10a)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/d136509d-c44b-456a-819d-3d843499afcc)

**Step-4- update `/etc/puppetlabs/code/modules/nagios/manifests/install.pp` file to ensure that the `nagios-nrpe-plugin` is installed**






