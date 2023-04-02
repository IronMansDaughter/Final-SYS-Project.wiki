# Configuration steps:

### Initial account creation
```
# Login as root
useradd -m SYS265Admin

# Add new user to wheel (sudo) group
usermod -aG wheel SYS265Admin

# Set the password
passwd SYS265Admin

# Log in as the new user
sudo -su SYS265Admin
```
### Change network settings

1. Using nmtui, change IP to 172.16.1.10/24, gateway to 172.16.1.2, DNS to 172.16.1.12 (and .13) and search domains to sys265.local
2. Save network changes and change the hostname to dhcp1.sys265.local
3. Restart the Computer

### Install DHCP server

Redundant DHCP is installed for milestone 2 on dhcp2