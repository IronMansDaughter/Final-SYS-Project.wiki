# dc2 Configuration
1. Just like before with our steps for "dc1"
2. Create new password 
3. Go into "sconfig" 
4. Everything is same before Except the IP address and Preffered DNS address is 172.16.1.13 instead of 12
5. Change hostname to "dc2"
6. Restart box and run "powershell" command 
7. As before we first do " Install-WindowsFeature AD-Domain-Services -IncludeManagementTools" 
8. Then “Install-ADDSForest -DomainName sys265.local” For this step you need to shut down your other dns server (dc1) so you can use the sys265.local domain this makes it so the dns server can run on dc1 or dc2. 
9. Give it records as you did for dc1 
10. Ready to go 