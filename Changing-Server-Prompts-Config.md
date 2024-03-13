Per ticket #752

Editing the bash prompts to describe the purpose of the machine

## **Editing ~/.bashrc**

Here I am on the application server and adding the line:
`PS1="\e[32mApplicationServer>\e[0m "`
![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/f82baf69-3992-4f04-8a67-f385b0e53975)

and after `source ~/.bashrc` now the prompt reads "Application Server" and is colored green

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/ba8b199b-c3b2-414d-808a-3ab5f4cc89ca)

Purple for the Management Server:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/dd35fcba-c0fc-4a78-a0ce-896c2094472e)

Blue for the Database:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/caae80bd-eb1d-49d1-973f-5d60fc35c1b3)

And red for the backup:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/416fb09b-9d6f-40a1-955a-19cc646fb4f8)

## Password Change

Here also I swapped the passwords of our Backup and Management servers to reflect their new roles, before they were the wrong way around

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/f16e4282-7249-4e99-8317-89ac324088a2)
![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/b9d739ac-fd05-42c4-8ce9-7afa744cf70b)

## Sudo puppetserver symlink

On the management server I added a symbolic link so that we can easily use `sudo puppetserver` instead of the whole path directory every time

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/8d29f10c-c337-4a06-a5fb-75cba4a4b110)


