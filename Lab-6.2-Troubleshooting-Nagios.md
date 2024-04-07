Finding the check command that nagios will use at 
`/etc/nagios3/conf.d/`

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/d1617f94-9969-42a2-a696-cf48f9701293)



Looking at the arguments of the command at  `/etc/nagios-plugins/config/`

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/ce3e62d5-8446-4106-b469-13a779815a56)



Trying to use check_mysql

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/13a71fef-8e53-4ab2-8457-b75867b5cf84)

But its trying to connect without a username and password.


![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/236126ea-47f8-4210-a1f5-44151f644a39)

So we have to create a user on our mariaDB database server:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/bf4f8d4a-c4f9-4764-8c27-ff5f9b4103f8)


![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/a3e523c9-f882-4a78-bd42-2dc3405e3acd)

Then trying to connect with the newly made username and password but still a fail

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/fefcf49e-1550-4a60-84f2-88e2ddea3afc)

This was because it mariadb was only accepting connections from its loopback address so I changed it to allow all connections:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/82c1c693-86c3-4cb8-a5e6-0998480b76bf)

Successful:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/54b91ef5-dfb7-4914-bb6d-1c7b5e398920)



