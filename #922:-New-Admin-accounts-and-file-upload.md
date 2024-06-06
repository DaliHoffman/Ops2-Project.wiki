Link to ticket: https://rttest.ict.op.ac.nz/Ticket/Display.html?id=922


#### Step 1:
I first tried to make accounts using the dashboard when logged in as an admin but you cant set a password there as it sends a password set email to the user

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/a68efc9b-06cb-42b0-835b-1cca06e9baeb)

#### Step 2:
So on the app server I issued the command to create the admin account and it prompts you for a password

``sudo -u www-data php occ user:add --email "admin1@hotmail.com" --group admin --display-name "Admin 1" admin1``

[![asciicast](https://asciinema.org/a/7jydqD8DKnNpOZKVQJ9HojttG.svg)](https://asciinema.org/a/7jydqD8DKnNpOZKVQJ9HojttG)

#### Step 3:
Then logged in on the web interface as the new admin accounts:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/a162c4fa-aa98-443b-999b-8401a354a265)


#### Step 4:
And dragged and dropped the requested ISO file from my local pc to the admins documents folder

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/9794f293-2f1a-4447-8983-0605fb2f4984)


The uploads took a while:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/a88edf5c-258b-47fe-935e-2aad7268ed88)
