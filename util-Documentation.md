# util1 Configuration 

1. Our Util boxe is a CentOS 7 Operating System so we are pretty familiar with it
2. First we want to create a named user “useradd SYS265Admin”
3. Then give it a password “passwd SYS265Admin”
4. Then add it as a sudo user “usermod -aG wheel SYS265Admin” 
5. Then we need to set up our internet connection and we will do this through nmtui 
6. “Nmtui”
7. “Edit Connection”
8. Change IPv4 to manual then go to show 
9. Ip address = 172.16.1.15/24
10. Gateway = 172.16.1.2 
11. Add two DNS servers
12. DNS server 1 = 172.16.1.12
13. DNS server 2 = 172.16.1.13
14. Add search Domain = sys265.local
15. Hit ok then change system hostname in our case we changed it to util1 
16. “Systemctl restart network”
17. “Systemctl status network” to see if it is running 
18. Then we add our records into our dns manager on mgmt1 and we are then connected to the internet

# Joining Util to the Domain

**Step 1:** Install packages with this command -> `sudo yum install realmd sssd samba-common oddjob oddjob-mkhomedir adcli`

Note: You may need to re-install some of these packages later if they do not install properly.

**Step 2:** Edit the /etc/krb5.conf file and set the default_realm parameter to your domain name 

Example image below:

![image](https://user-images.githubusercontent.com/90567442/229545667-91288aea-3da3-4c5a-a2b4-3f5cddf48c71.png)

**Step 3:** Join Util (CentOS 7 machine) to the domain with this command -> `sudo realm join --user=SYS265Admin sys265.local` -> then type in your password 

**Step 4:** Next verify that the join was successful with the following command -> `sudo realm list` 

Output should look like this:

![image](https://user-images.githubusercontent.com/90567442/229549209-5b77605d-115d-41aa-927c-f7dbd32ff1dd.png)

**Step 5:** After, configure the sssd service to authenticate users from the domain with the following command -> `sudo authconfig --enablesssd --enablesssdauth --update`

**Step 6:** Lastly, restart the "sssd" service and check its status with the following commands -> `sudo systemctl restart sssd` and then `sudo systemctl status sssd`

Output should look like this: 

![image](https://user-images.githubusercontent.com/90567442/229548811-c72d3ef7-d4c2-49b8-9512-5c099110fe02.png)

**Step 7:** Append the domain group to /etc/sudoers with `visudo`: 
```
## Allows people in group linux-admins@sys265.local to run all commands
%linux-admins@sys265.local ALL=(ALL) ALL
```

ALL DONE!!!
