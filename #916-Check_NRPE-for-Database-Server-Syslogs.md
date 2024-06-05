#   *Check_NRPE for Database Server Syslogs*   #
Link for reference: https://rttest.ict.op.ac.nz/Ticket/Display.html?id=916

Aim of lab: **Create and apply a script to check SysLogs of our database Server**

#### Step 1: Write script and place it in the `usr/lib/nagios/plugins` Directory

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/b7f1ff6d-113e-4d76-8bae-b2465a8356aa)


#### Step 2: Edit `nrpe.cfg` in the puppet labs nrpe module to reference the command which has been created.
 
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/f34532bd-81b6-4056-a420-1c0568df6bc3)

![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/1af8f692-c9c8-47eb-998c-4047cc7e4f0e)


#### Step 3: Add the service to `service.pp` file and apply to the database server in the nagios puppet module 

#### Step 4: Verify service running as intended 
![image](https://github.com/DaliHoffman/Ops2-Project/assets/90590030/89fb47a7-d2d6-46da-a62c-2a963a62c647)
"Working as intended as our service was overloaded recently"



