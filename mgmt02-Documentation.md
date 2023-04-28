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
* First you want to make a deployer account on all machines you want to controller with the same account name and password 
* After that you want to created a /etc/sudoers.d/sys265 file on all these machines, in there you will make sure that all deployer accounts do not need passwords and it will look like this 

![image](https://user-images.githubusercontent.com/90576946/231554461-fa1d95c3-acd1-4be3-82bd-4345eb4848be.png)

* Next as your deployer user on our controller box (MGMT2) we want to create an RSA keypair with a passphrase private key and using ssh-copy-id we will add this public key just generate to the accounts we want to control 
* To ssh-copy-id a key it will look something like this 

![image](https://user-images.githubusercontent.com/90576946/231554956-d68f5bd6-c05b-4659-8831-81d77d215f8a.png)

* Make sure where it says "id_rsa.pub" that is the path to your public key, I just moved to the directory on which this public key was stored so I did not have to specify it. 
* After running that command it was ask you would like to connect to whatever box you are moving the key onto and then ask for a password for that key
* Once you are done that all you have to do is run the following command 

* "ssh-add -t 14400" enter in your password that you entered when you created your keys and from there you can ssh passwordless into the boxes on which you sent your public key to  

# Ansible Service Installation
* We chose to do a ansible-galaxy package called "geerlinguy.nginx"
* First thing we do is download this package in our roles sub directory we created inside of our ansible directory, the command looks like this 
* "ansible-galaxy install geerlingguy.nginx"
* From there we have to create our .yml playbook for this to be configured to a server so we created a file called "nginx.yml" and this is what the configuration looked like: 

![image](https://user-images.githubusercontent.com/90576946/235032494-b1e39187-3bb0-431f-899b-0fc7f04852fd.png)

* Now we have to run this playbook and to do that you have to do the following command 
* "ansible-playbook -i inventory.txt nginx.yml" 
* This will install the server onto your target host and from there you can go to our windows workstation and browse to util1 nginx server through the ip address. 
 
![image](https://user-images.githubusercontent.com/90576946/235032815-99c8a8c5-fc4f-4fc5-aebf-cdfac2eacba6.png)


# Installing apt-packages with ansible
* First thing we want to do is create our playbook in the same directory as before and configure it (watch out for syntax errors) 

![image](https://user-images.githubusercontent.com/90576946/234715078-818ecbb3-b035-4cc0-968a-57a487102f6a.png)

* Now we want to run this playbook so that it will install the apt package to our intended destination
* If successful it will look like so 

![image](https://user-images.githubusercontent.com/90576946/234715319-b1e18eaf-417c-469c-8209-51bbe45b7b4b.png)

* Now to check if it worked you can go over to docker and do the follow command and you should get the same output

![image](https://user-images.githubusercontent.com/90576946/234715417-cd2177f9-687d-490c-943f-42e36653af56.png)


# Installing Yum Packages with Ansible 

* Same thing as before we want to create another playbook in the same directory for our target host which will be docker in this example

![image](https://user-images.githubusercontent.com/90576946/234715694-408e8fba-a861-49a8-9c59-a9166962b372.png)

* From there you do the same thing as before when running a playbook just make sure you specify the playbook you want to run, if it worked it should look like so: 

![image](https://user-images.githubusercontent.com/90576946/234715840-17ed943b-6386-4a63-8749-794abec4356b.png)

* To make sure that it was installed go to your docker box or ssh into it either one will work and do the following command 

![image](https://user-images.githubusercontent.com/90576946/234715951-9547903c-9a23-4347-94fa-8d247fb954fa.png)

# Adding new user with Ansible 

* Again we want to add this new .yml file into the same directory as before and configure it.

![image](https://user-images.githubusercontent.com/90576946/234716108-2e292c52-09a9-4cfd-93bb-f0b756a272bf.png)

* Now to run it we would do the same thing as before 

![image](https://user-images.githubusercontent.com/90576946/234716239-abf46c9e-5a74-436b-90ee-12c2810d55f3.png)

* Now to check for the new user we are going to head over to util 1 and type the command "cat /etc/passwd" and at the very bottom you will see your new user

![image](https://user-images.githubusercontent.com/90576946/234716360-7974aa4a-49fa-45c4-911b-0a3f476fb991.png)

# Add new Windows domain user with Ansible 
* First we want to download a certain module to use and that is called the "ansible.windows" ansible module
* From there we can configure our .yml file in the same directory as before 

```
- name: Windows Domain User Creation
  hosts: windows
  gather_facts: no
  tasks:
  - name: Create User testuser
    win_shell: New-ADUser -Name "testuser" -AccountPassword (ConvertTo-SecureString "SYS265Admin" -AsPlainText -Force) -Enabled $true -UserPrincipalName "testuser@sys265.local" -PasswordNeverExpires $true -Path "CN=Users,DC=sys265,DC=local"
```

* Then you have to install ansible on the windows box that you are targeting which is mgmt1 for us. All you have to do is install chocolatey then from there use the choco command to install ansible 
* "choco install ansible"
* Now once both systems have ansible you can run the playbook as we do before 
* "ansible-playbook -i inventory.txt specific_file.yml" 
* Now you can check your OU and your user will be added.

