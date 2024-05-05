I've decided to go with opennms for my installation.

Make sure that you have completed the Network Management Lab and that all VMs are in a good place.

Used Resources from:
https://www.opennms.com/horizon/ 
https://www.webhostingchennai.co.in/blog/installing-opennms-on-centos-7/



# Installation/Config

Run the following commands.

`sudo yum -y install https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm`
`sudo yum -y install postgresql12-server postgresql12`
`sudo /usr/pgsql-12/bin/postgresql-12-setup initdb`
`sudo systemctl enable --now postgresql-12`
`sudo -i -u postgres createuser -P opennms`

Enter your desired password for the user you create with the last command (It will ask twice).


Create the password for the postgres user._

`sudo -i -u postgres createdb -O opennms opennms_`
`sudo -i -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'SPAdmin802';"`


SPAdmin802 is the password set for the postgres user.

Utilize the following command to make changes to your config file. 

`sudo vi /var/lib/pgsql/12/data/pg_hba.conf`

At the very bottom, change "ident" to "md5"
![image](https://github.com/RileyBashaw/SYS265/assets/112733012/d4e33333-dc14-49e4-9ef4-1919fe6c13bf)

Start editing by pressing "s" when you're done, hit "esc" and type ":wq" to save and quit.


Use the following command to reload.

`sudo systemctl reload postgresql-12`


