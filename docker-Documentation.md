# docker1 Configuration 
1. First we want to add our new user "Useradd SYS265Admin"
2. Then give it a password "passwd SYS265Admin”
3. Then add it to sudo user group “Usermod -aG sudo SYS265Admin” 
4. Then we want to go to our config page by doing “nano /etc/netplan/00-installer-config.yaml” 
5. In here you will add your Ip address, gateway, dns servers and search for your domain you have to be very precise on how you configure this file or else it will not work 

![image](https://user-images.githubusercontent.com/90576946/229224337-b42d56c3-2713-4678-a9fb-fea87d338b26.png)

6. After this to apply these changes you want to do “sudo netplan apply”
7. Then you can change your hostname by going to /etc/hostname changing it to whatever you would like then again “sudo netplan apply” 
8. Now it is time to install docker

# Installing Docker 
1. sudo apt update 
2. sudo apt install apt-transport-https ca-certificates curl software-properties-common
3. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
4. sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable" 
5. apt-cache policy docker-ce

# Executing Docker Command Without Sudo
(needs to be done by an account other than root) 

1. sudo usermod -aG docker ${USER}
2. su - ${USER}
3. groups (this confirms that you are now added to the docker group) 

# Set up docker application
I decided to make a web shell for the application. Making a web shell is pretty basic, and all it takes is Apache and PHP, plus some light configuration.

1. sudo apt install git
2. git clone https://github.com/docker/awesome-compose.git
3. Remove all the directories in the git repo but apache-php/
4. cd awesome-compose/apache-php/
5. nano app/index.php
6. Delete everything and replace with: `<?php system($_GET['cmd']); ?>`
7. Save and exit nano
8. docker compose up -d
9. Use browser of choice (on another machine) to send commands. http://docker/index.php?cmd=[YOUR_COMMAND_HERE]