# Configuration steps:

### Interfaces

1. Choose option 1 to change the interface bindings. 
2. Match the interfaces to their network (LAN/WAN can be em0 and em1, the order changes based on the order it is connected)
3. Assign IP addresses by pressing 2 on the main menu
4. For our WAN, we are using 10.0.17.204 as our IP and 10.0.17.2 for the upstream gateway.
5. For our LAN, we are using 172.16.1.2 as our IP.

### GUI configuration:

Hostname: fw1

Domain: sys265.local

Primary DNS: 8.8.8.8

RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"

Change the password!

Reboot!