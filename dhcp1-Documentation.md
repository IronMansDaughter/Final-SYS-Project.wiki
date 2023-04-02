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

1. `sudo yum install dhcp`
2. `sudo nano /etc/dhcp/dhcpd.conf`
3. Paste the following config and save changes
```
subnet 172.16.1.0 netmask 255.255.255.0 {
    range 172.16.1.100 172.16.1.150;
    option routers 172.16.1.2;
    option domain-name-servers 172.16.1.12, 172.16.1.13;
    option domain-search "sys265.local";
    default-lease-time 3600;
    max-lease-time 7200;
}
```
4. Restart DHCPD: `sudo systemctl restart dhcpd`
5. Enable DHCPD to run automatically: `sudo systemctl enable dhcpd`
6. Add DHCP rule to the firewall and reload it `firewall-cmd --add-service=dhcp --permanent`, `firewall-cmd --reload`