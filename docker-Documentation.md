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
9. sudo apt update 
10. sudo apt install apt-transport-https ca-certificates curl software-properties-common
11. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
12. sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable" 
13. apt-cache policy docker-ce
# Executing Docker Command Without Sudo 
14. sudo usermod -aG docker ${USER}
15. su - ${USER}
16. groups (this confirms that you are now added to the docker group) 