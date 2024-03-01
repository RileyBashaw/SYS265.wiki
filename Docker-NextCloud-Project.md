Referred to https://www.cherryservers.com/blog/install-nextcloud-docker.

Requires docker-compose and docker to be installed prior to installation, follow online resources to install them!

NextCloud is a self-hosted, Google Drive alternative that can allow for you to access files locally and externally from your network.

To start, ssh into your server (In my case, ssh riley@docker01-riley)

Enter your password and enter your server.

Ensure that Docker and Docker Compose are on your server with "systemctl is-active docker" and "docker-compose --version".

Make sure that your systems packages on the server are all up to date with "apt update && apt upgrade"

I didn't update the server hostname since I will be using my current hostname to connect "docker01-riley" however you can user "sudo nano /etc/hostname" to change that if you wish.

In order to create a local user with sudo and Docker access, use "adduser riley" and "usermod -aG sudo riley" and "usermod -aG docker riley". Replace "riley" with your own desired username.

Use system command "reboot" in order to reboot your server once these changes are made, but do it within your Docker VM and not via SSH, as I had trouble getting it to work via SSH.

In my case, I used PFSense as my firewall so I didn't need to use a firewall via Ubuntu, however if you'd like you can use ufw in order to set that up.

Use the following:

sudo ufw enable
sudo ufw allow 22/tcp 
sudo ufw allow 80/tcp 
sudo ufw allow 443/tcp

Use "sudo reboot" once again to apply these changes.


ssh back into your server as the new user that you have created! In my case, it would be "ssh riley@docker01-riley".

Now, create and enter the directory for your nextcloud service:

mkdir nextcloud
cd nextcloud

Create your .env file, which will be used for storing sensitive information like your passwords and keys.

sudo nano db.env

Copy and paste the following format into your db.env file and customize with your own passwords and username.

MYSQL_ROOT_PASSWORD=yoursqlrootpassword
MYSQL_PASSWORD=yourmysqlpassword
MYSQL_DATABASE=db
MYSQL_USER=yourmysqluser


Now, we're going to create the docker-compose.yml file. Use "sudo nano docker-compose.yml". Make sure you are in your nextcloud directory as well prior to creating this file!

Copy and paste the following text to the file and save it once you've customized your password.

version: '3'

services:
  db:
    image: mariadb
    restart: unless-stopped
    command: --transaction-isolation=READ-COMMITTED --binlog-format=ROW --innodb-file-per-table=1 --skip-innodb-read-only-compressed
    volumes:
      - db:/var/lib/mysql
    env_file:
      - db.env

  redis:
    image: redis
    restart: always
    command: redis-server --requirepass your_redis_password

  app:
    image: nextcloud:latest
    restart: unless-stopped
    ports:
      - 8080:80
    links:
      - db
      - redis
    volumes:
      - nextcloud:/var/www/html
    environment:
      - MYSQL_HOST=db
      - REDIS_HOST_PASSWORD=your_redis_password
    env_file:
      - db.env
    depends_on:
      - db
      - redis
volumes:
  db:
  nextcloud:

Now that you've got the configuration completed, it's time to install Nextcloud on your Docker!

Within your nextcloud directory, type "docker-compose up -d". Once the command has run and your container has been successfully created, use "docker-compose ps" to see the active containers that are running. See the image below for a reference as to what that looks like.


![image](https://github.com/RileyBashaw/SYS265/assets/112733012/07a47b51-608e-4cc0-99d0-b644b8870dad)
Screenshot of the active containers.

I didn't need to set up HTTPS for Nextcloud, so I'm going to skip over that, however if you want to set up HTTPS for your Nextcloud server, use the reference provided below.

Reference: https://www.cherryservers.com/blog/install-nextcloud-docker


Once you have made it through the installation and everything is successfully running, you should now be able to access it via your browser. Assuming you went with the recommended HTTP port, it should be on port 8080. I used http://docker01-riley:8080 in order to access my Nextcloud via my browser, however you can replace "docker01-riley" with your own IP or localhost. You can also change your port if that is desirable, however you will need to make sure it is allowed through your firewall as well.

If successful, it should bring you to the Nextcloud admin page. Enter your username and password created earlier, and hit "Install". This will take a moment.

Install the recommended apps as I did, otherwise, skip.

Once completed, you will arrive at the default user dashboard. From here, you can start to add files, folders, and more, just like you would be able to in Google Drive. You can also check out the recommended files. To check that my installation was working, I created my own folder and uploaded a file as shown in the screenshot below!

![image](https://github.com/RileyBashaw/SYS265/assets/112733012/5d5c59fd-f8b5-47f1-a59d-8fed13f97d70)
Screenshot of a custom folder with the Docker Lab pdf uploaded within it.

