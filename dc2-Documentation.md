# dc2 Network Configuration 
1. Just like before with our steps for "dc1"
2. Create new password 
3. Go into "sconfig" 
4. Everything is same before Except the IP address and Preffered DNS address is 172.16.1.13 instead of 12
5. Change hostname to "dc2"
6. Now your network configurations are done
# Adding a Secondary Domain Controller
1. So now that we already have one domain controller on our DC1 box we need to add another one in order for are alternate DNS to work 
2. Open up server manage and install AD DS Role to selected server 
3. This is in roles and features and you will just click on "Active Directory Domain Services" then click next and install 
4. It will say configuration required however the installation was complete
5. Now we need to promote this server to domain controller 
6. Go to the yellow icon at the Top and then click on "Promote this server to a domain controller" 
7. Click "Add a domain controller to an existing domain"
8. Then enter in administrator credentials
9. Then on the DC options page DNS and GC should be checked and enter a password for the Directory Services Restore Mode
10. On the "Additional options" page select where you want this server to replicate from 
11. Then install these options you may get some prerequisites warnings, however, you should be good to install 
12. Now we need to Verify Secondary Domain Controller 
13. On "active Directory Users and Computers check your user and computer accounts and make sure Active Directory Users and Computers is connected to your new DC. 
14. After this as long as dc1 or dc2 is up you'll have a functional dns server
