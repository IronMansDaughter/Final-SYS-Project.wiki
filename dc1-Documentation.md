# Configuration Steps 
1. Create New Password
2. Go into "sconfig" 
3. Type in correct network address settings by navigating to what you want to change with numbers on your keybaord
4. 172.16.1.12 for IP address and for Preferred DNS server
5. Sense this is either running or not running as a main dns server we DO NOT have to put down a alternate DNS server address 
6. Then changed the hostname to "dc1"
7. Box gets restarted and we are ready to install ADDS 
# DNS Configuration 
1.. "powershell" 
2. "Install-WindowsFeature AD-Domain-Services-IncludeMangementTools"
3."Install-ADDSForest -DomainName sys265.local" 
4. Restart your box then add it to your records on mgmt1 
5. After this your ADDS and DNS services are ready to go. 