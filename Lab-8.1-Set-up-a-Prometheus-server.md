Installing the prometheus binary: 

`wget https://github.com/prometheus/prometheus/releases/download/v2.18.0-rc.1/prometheus-2.18.0-rc.1.linux-amd64.tar.gz`

Unpacking:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/4ea8e710-4c1e-489a-a10f-b610dcb80b2f)


Inspecting the yaml file layout:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/012145ed-fc31-425e-a436-227bfb69b805)


Running for the first time:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/88c35b23-381d-4fca-a94a-192a752ff60e)


We encountered a problem with polytech network policies that denies web scraping so we cant view it right now on polytech machines.
![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/c91ae3bd-07fe-46dc-a531-1b762bcee8ae)
But using mobile data allows us to access the site.

Now we set up a node exporter to give data to prometheus 

`wget https://github.com/prometheus/node_exporter/releases/download/v1.0.0-rc.0/node_exporter-1.0.0-rc.0.linux-amd64.tar.gz`

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/bae99140-0805-4630-8ff2-1e0955b43620)


Changing the prometheus yaml to find data at the new target metric ip:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/b0e5ef5a-a60e-4dcb-a331-618f8d482933)

We have to run the node exporter in the background for prometheus to find it, so we make a unit file: 
![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/f31c9301-e64d-4f13-a609-186ce5f756c4)

Now it will run on system boot and is a daemon:

![image](https://github.com/DaliHoffman/Ops2-Project/assets/104882313/5c6df407-51e9-4434-9d37-f775b6fdf46e)

And it can be checked at the link









