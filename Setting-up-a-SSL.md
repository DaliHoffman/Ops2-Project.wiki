# Implementing Self-Signed SSL for OwnCloud on Ubuntu 20.04

## Prerequisites
- Ubuntu 20.04 server with Apache installed
- OwnCloud installed and running
- OpenSSL installed

## Step 1: Install Apache and OpenSSL
Ensure Apache and OpenSSL are installed on your server.
```bash
sudo apt update
sudo apt install apache2 openssl

## Step 2: Create Directory for SSL Certificate

Create a directory to store the SSL certificate and key.

`sudo mkdir /etc/apache2/ssl`

## Step 3: Generate the Self-Signed SSL Certificate

Use OpenSSL to generate the SSL certificate and key.

`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/apache-selfsigned.key -out /etc/apache2/ssl/apache-selfsigned.crt`

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/25f09c87-339f-448c-95c5-cf9b6bdf066a)

During this process, you’ll be asked to provide information such as your country, state, city, organization name, and a common name (your domain name or server's IP address).

## Step 4: Configure Apache to Use the SSL Certificate

Create a new Apache configuration file for the SSL-enabled site.

```
<VirtualHost *:443>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/owncloud

    Alias /owncloud "/var/www/owncloud/"
    <Directory /var/www/owncloud/>
        Options +FollowSymlinks
        AllowOverride All
        <IfModule mod_dav.c>
            Dav off
        </IfModule>
        SetEnv HOME /var/www/owncloud
        SetEnv HTTP_HOME /var/www/owncloud
    </Directory>

    SSLEngine on
    SSLCertificateFile /etc/apache2/ssl/apache-selfsigned.crt
    SSLCertificateKeyFile /etc/apache2/ssl/apache-selfsigned.key

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/4ae40819-ad4a-4908-9a36-4e63963c93c0)

Replace webmaster@localhost with your actual email address.

## Step 5: Enable the SSL Module and Site

Enable the SSL module and the new site configuration, then restart Apache.

```
sudo a2enmod ssl
sudo a2ensite owncloud-ssl.conf
sudo systemctl restart apache2
```

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/2a9b430a-b3a5-42f1-8720-cab480a4c124)

## Step 6: Redirect HTTP to HTTPS

Update your existing 000-default.conf to redirect HTTP traffic to HTTPS.

```
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/owncloud

    Alias /owncloud "/var/www/owncloud/"
    <Directory /var/www/owncloud/>
        Options +FollowSymlinks
        AllowOverride All
        <IfModule mod_dav.c>
            Dav off
        </IfModule>
        SetEnv HOME /var/www/owncloud
        SetEnv HTTP_HOME /var/www/owncloud
    </Directory>

    RewriteEngine On
    RewriteCond %{HTTPS} off
    RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R=301,L]

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/46c13efa-7b20-4fbe-9de6-4348f116905c)


Enable the rewrite module if it is not already enabled.

`sudo a2enmod rewrite`

Restart Apache to apply the changes.

`sudo systemctl restart apache2`

## Test that SSL is working as intended

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/81914697-10f0-4f10-b77f-0b6b9179656e)


## As our System Administrators currently do not have access to a free domain, we are utilizing a self-signed SSL certificate. However, we acknowledge the importance of enhancing security measures. Once a domain name is supplied or approved by our stakeholders, we will promptly generate a certificate for the application. This will provide a more secure experience for our users, ensuring their data remains protected during transmission.


