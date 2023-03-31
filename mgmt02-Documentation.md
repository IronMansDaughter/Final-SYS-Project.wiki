# User Configuration

`Steps:`
- Once logged in using default credentials, create a sudo user with the following commands:

`adduser <name>`

`<enter password>`

`usermod -aG sudo <name>` (adds sudo privileges to the user)

`su - <name>` (switches user)

![image](https://user-images.githubusercontent.com/90567442/228910507-3d894254-a6a7-4214-9671-c4fdc961b394.png)

![image](https://user-images.githubusercontent.com/90567442/228911532-28bc284a-1c0c-4a9a-96ba-fb2edee0f703.png)



# Netplan File Configuration:

Use the vi editor and locate the file "/etc/netplan/00-installer-config.yaml"

![image](https://user-images.githubusercontent.com/90567442/228910351-f9d7b102-8782-4af8-869a-9b69a1540b93.png)
