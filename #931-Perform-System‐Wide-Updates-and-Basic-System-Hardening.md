#   *#931 Perform System-Wide Updates and Basic System Hardening*   #

Aim of task: **Secure our SSH from potential attackers**

#### Step 1: Create a ssh_hardening module according to our normal structure
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/506fed40-e76b-40a7-ac11-9a2720726d7d)

#### Step 2: Define the Module Manifest
Create the main manifest file `init.pp` under the `manifests/` directory.

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/5887ecae-6985-428d-a5b3-908f842b0807)

#### Step 3: Create `jail.local` template to be used across our servers
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/004bc39b-5445-47bf-b34a-1065080f097d)

#### Step 4: Copy a public key from our gateway server to our authorized keys file on each of our servers before applying our modules.
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/b4cdce60-61fb-4d94-a26a-916e305cebd5)

"An example of our Database server applying the module"

#### Step 5: Apply our `puppet agent --test` to apply our changes

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/481acd2a-77ba-4827-b995-89e904f77564)

#### Conclusion:

#### Ensure SSH is Updated:

Ensures that the openssh-server package is up to date on the server.

#### Disable Root Login:

Modifies the SSH configuration file (sshd_config) to disable direct root login via SSH.
The line PermitRootLogin no is added to the sshd_config file to prevent root login.
Notifies the SSH service to restart (sshd) to apply the changes.

#### Install and Configure Fail2Ban:

Installs the Fail2Ban package to the server.
Creates a local configuration file (jail.local) for Fail2Ban with custom settings.
Ensures that Fail2Ban service is running and enabled.
Subscribes to changes in the Fail2Ban configuration file to trigger service restart if the configuration is updated.

#### Disable Password Authentication and Enable Public Key Authentication:

Modifies the SSH configuration file to disable password authentication (PasswordAuthentication no) and enable public key authentication (PubkeyAuthentication yes).
Ensures that SSH keys are used for authentication instead of passwords, improving security.
Notifies the SSH service to restart (sshd) to apply the changes.


