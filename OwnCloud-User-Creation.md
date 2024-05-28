#   Owncloud User Creation   #
Ticket Number: 893

Aim of lab: **Creating 20 Users, and distributing to the Team Manager securely**

#### Step 1: Create Puppet module
Follow standard practice of creating module for automating User creation on the ownCloud server

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/b9955e52-dd93-4002-b818-f4cc2735dcd6)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/107e9af4-2e24-49de-b36e-8b2aad880e3e)
" `init.pp` file "

#### Step 2: Create script for automating ownCloud User creation
```
#!/bin/bash

OWNCLOUD_DIR="/var/www/owncloud"
cd $OWNCLOUD_DIR
CREDENTIALS_FILE="/etc/owncloud_user_credentials.txt"
> $CREDENTIALS_FILE

create_user() {
  local username=$1
  local password=$2
  sudo -u www-data php occ user:add --password-from-env --display-name="$username" "$username" <<< "$password"
}

for i in $(seq -w 1 20); do
  username="ocuser$i"
  password=$(openssl rand -base64 12)
  create_user "$username" "$password"
  echo "$username:$password" >> $CREDENTIALS_FILE
done

echo "User credentials have been saved to $CREDENTIALS_FILE"
```

"To be placed in the files directory"

#### Step 3: Apply module to App-a server after including in the `site.pp` file

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/418941d4-545b-4bc5-bd1e-9ba74417c194)

#### Step 4: Run the script on the Application Server to create the users/ Verify User creation is successful 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/ccd56469-9384-4fd6-9126-36bb839cb8a4)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/a24fffb9-c588-4ee1-a984-e9e79707bd33)

"Users have been created successfully"
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/741e5b9d-d592-4508-b9a3-b9e5c82fa41e)
"Test login of multiple users"

#### Step 5: Encrypt text file to be sent to Team Manager

For this exercise we have chosen to use GPG (GNU Privacy Guard)

**Choose a secure passphrase when encrypting the file. This will be shared with the Team Manager in person**

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/660c6c09-87d4-400f-9db5-65aa76a87759)

#### Step 6: Send .gpg to the Manager for decryption while remembering passphrase


### How to Decrypt .gpg files

**Decryption Instructions for Team Manager (Windows)**

**Install GPG for Windows:**

1. Download and install Gpg4win from [gpg4win.org](https://www.gpg4win.org/).

**Decrypt the File:**

1. Open a command prompt.
2. Navigate to the directory containing the encrypted file.
3. Run the following command:
    ```shell
    gpg -d owncloud_user_credentials.txt.gpg > owncloud_user_credentials.txt
    ```
4. Enter the passphrase when prompted.

By following these steps, you can securely transfer and decrypt the file on your Windows computer.

**Decryption Instructions for Team Manager (Linux)**

**Install GPG for Linux:**

1. GPG is often pre-installed on Linux distributions. If not, you can install it using your package manager. For example, on Debian-based systems (e.g., Ubuntu), you can install GPG by running:
    ```bash
    sudo apt-get install gnupg
    ```

**Decrypt the File:**

1. Open a terminal.
2. Navigate to the directory containing the encrypted file.
3. Run the following command:
    ```bash
    gpg -d owncloud_user_credentials.txt.gpg > owncloud_user_credentials.txt
    ```
4. Enter the passphrase when prompted.

By following these steps, you can securely transfer and decrypt the file on your Linux computer.


