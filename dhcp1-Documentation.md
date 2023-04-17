# Configuration steps:

[ALL CONFIG FILES FOR THIS MACHINE ARE FOUND HERE](https://github.com/IronMansDaughter/Final-SYS-Project/tree/main/dhcp1)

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
#
# DHCP Server Configuration file.
#   see /usr/share/doc/dhcp*/dhcpd.conf.example
#   see dhcpd.conf(5) man page
#
authoritative;

failover peer "dhcp-failover" {
  primary;
  address 172.16.1.10;
  peer address 172.16.1.11;
  max-response-delay 60;
  max-unacked-updates 10;
  mclt 3600;
  split 128;
  load balance max seconds 3;
}
subnet 172.16.1.0 netmask 255.255.255.0 {
  pool {
    failover peer "dhcp-failover";
    range 172.16.1.100 172.16.1.150;
  }
  option routers 172.16.1.2;
  option domain-name-servers 172.16.1.12, 172.16.1.13;
  option domain-name "sys265.local";
  default-lease-time 86400;
  max-lease-time 86400;
}
```
4. Restart DHCPD: `sudo systemctl restart dhcpd`
5. Enable DHCPD to run automatically: `sudo systemctl enable dhcpd`
6. Add DHCP rule to the firewall and reload it `firewall-cmd --add-service=dhcp --permanent`, `firewall-cmd --reload`