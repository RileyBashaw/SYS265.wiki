I've decided to go with opennms for my installation.

Make sure that you have completed the Network Management Lab and that all VMs are in a good place.

Used Resources from:
https://www.opennms.com/horizon/ 
https://www.webhostingchennai.co.in/blog/installing-opennms-on-centos-7/
Chatgpt.com for troubleshooting



# Installation/Config

Run the following commands.

sudo yum -y install https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm
sudo yum -y install postgresql12-server postgresql12
sudo /usr/pgsql-12/bin/postgresql-12-setup initdb
sudo systemctl enable --now postgresql-12
sudo -i -u postgres createuser -P opennms

Enter your desired password for the user you create with the last command (It will ask twice).


Create the password for the postgres user._

sudo -i -u postgres createdb -O opennms opennms_
sudo -i -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'SPAdmin802';"


SPAdmin802 is the password set for the postgres user.

Utilize the following command to make changes to your config file. 

`sudo vi /var/lib/pgsql/12/data/pg_hba.conf`

At the very bottom, change "ident" to "md5"
![image](https://github.com/RileyBashaw/SYS265/assets/112733012/d4e33333-dc14-49e4-9ef4-1919fe6c13bf)

Start editing by pressing "s" when you're done, hit "esc" and type ":wq" to save and quit.


Use the following command to reload.

`sudo systemctl reload postgresql-12`


Use the following commands to install OpenNMS along with it's dependencies:
(Make sure you are Sudo or using Sudo to install the commands)

yum -y install https://yum.opennms.org/repofiles/opennms-repo-stable-rhel7.noarch.rpm
rpm --import https://yum.opennms.org/OPENNMS-GPG-KEY
yum -y install opennms
sudo yum -y install epel-release
sudo yum -y install R-core
sudo yum -y install yum-utils
sudo yum-config-manager --disable opennms-repo-stable-*

(Personally had difficulty with the first line, mistook rhel7 for having a "one" instead of "l".)



sudo -u opennms vi /opt/opennms/etc/opennms-datasources.xml

Use this command to access the XML config file. Change the password and name to what you set earlier for both admin and user.


Additional Installations:

sudo /opt/opennms/bin/runjava -s
sudo /opt/opennms/bin/install -dis
sudo systemctl enable --now opennms


I had an issue when trying to enable opennms, where "sudo /opt/opennms/bin/install -dis" seemed to have worked, but I got an error when trying to enable.

I was able to fix it by running the command as opennms:

sudo -u opennms /opt/opennms/bin/install -dis











