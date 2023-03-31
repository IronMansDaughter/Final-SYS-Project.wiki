# User Configuration

`Steps:`

When turning on your machine it will ask you do create a password for the built in administrator.

Once you do that you will use that account to set everything else up

# Address Configuration

Use the gui and click on the network symbol in the bottom right of the screen

Select your network and go into ipv4 properties/settings

Change the addresses and DNS servers

Your settings should look like this:

![image](https://user-images.githubusercontent.com/90567442/229220258-0c821d0c-62fc-4fcc-b3ca-13c657a7e9af.png)

# Adding Active Directory

- Right click on all servers and click add a server -> then DNS lookup your DC server ip address -> then add the server 

- To fix the Kerberos error just right click on the server and select manage as and then input your user and the password and then the server should come online

- Also don't forget to install the tools and features on management like AD tools, etc.

# Configuring DNS Records

Steps:

- Right click on DNS on the left side menu bar and the select DNS manager

- Once inside the DNS manager navigate to the forward look up zone and start adding AAA records for all your boxes

- Then create a reverse zone and then create all the PTR records

The forward zone records should look something like this:

![image](https://user-images.githubusercontent.com/90567442/229225594-b2ed43ea-8f96-4a5e-8959-55cd3c6af69c.png)

The reverse zone should look something like this:

![image](https://user-images.githubusercontent.com/90567442/229225686-de66dc9f-ba67-4e1d-81db-5ede1d5ecef1.png)


