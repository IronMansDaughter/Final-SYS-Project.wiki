# User Configuration

`Steps:`
Once logged in using default credentials, create a sudo user with the following commands:

Creates user:

- `adduser <name>`

Creates password:

- `<enter password>`

Adds sudo privileges to the user

- `usermod -aG sudo <name>` 

Switches the user to your newly made sudo user

- `su - <name>` 

Below is an example image showing my newly made sudo user:

![image](https://user-images.githubusercontent.com/90567442/228910507-3d894254-a6a7-4214-9671-c4fdc961b394.png)

# Hostname Configuration:

Use vi editor to locate and open the file, "/etc/hostname"

Open this with sudo permissions and then edit the hostname there to the one you want

- `sudo vi /etc/hostname`

Quit and save file

- `:wq`

Example image of what new hostname is after editing file

![image](https://user-images.githubusercontent.com/90567442/228911532-28bc284a-1c0c-4a9a-96ba-fb2edee0f703.png)



# Netplan File Configuration:

Use the vi editor and locate the file "/etc/netplan/00-installer-config.yaml"

Change and configure the netplan file with the addresses and information that you have.

Example image below:

![image](https://user-images.githubusercontent.com/90567442/229310040-620fbc74-b812-4e26-8e08-086773d69be5.png)

After you you finish editing the netplan file, make sure to save and quit(:wq) and then use the command: `"sudo netplan apply"`, so the changes will be applied

# Ansible Controller and Nodes Configuration 