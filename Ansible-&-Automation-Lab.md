Had to use a different method to set up the network on the Ubuntu 22.04 Controller.

Followed the source information and changed the 00-installer-config.yaml.

Source: https://unix.stackexchange.com/questions/724273/how-to-configure-a-network-interface-on-ubuntu-server-22-04

Make sure to use "sudo netplan generate" and "sudo netplan apply" in order to save your network configuration.


In order to change the hostname use the following command:

sudo hostnamectl set-hostname controller-riley (controller-riley is my chosen name)

Ran into some issues with my .yaml file for the controller-riley server, I added search for "riley.local" to my nameservers section which fixed my issue of not being able to use nslookup.

![image](https://github.com/RileyBashaw/SYS265/assets/112733012/dfc371e1-311a-4821-aa40-4f9d5dba71b9)



