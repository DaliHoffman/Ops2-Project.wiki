# Lab 3.1 Creating a Puppet Module

## Introduction
A Puppet module is a collection of related resources that can be applied to a node as a single unit.
For example, you may want to manage a service, together with its configuration files. In this lab,
we’ll create a simple module to manage sudo

**Creating the module** 

Make appropriate directories and files

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/43f43660-297d-40ff-85a0-6a3f75b00352)

Edit init.pp appropriately

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/3b7267b4-26e6-4e54-9df2-e3f32e12024d)

Move sudoers file into required directory

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/36473dba-95cb-402a-8fdd-f8a00ec1756d)

Change permissions to allow puppet agent to read file

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/bf329594-bfb0-4371-9e3e-3ae258e702e4)


**Assigning to servers**

Add `include sudo` to appropriate servers in the `site.pp` file

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/989322dd-4dd0-4fbd-84a4-1e0b7f06b8b7)

Run puppet agent command to verify no issues 

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/9c62864f-6c3c-4f5d-b227-bfc6a268fa84)


