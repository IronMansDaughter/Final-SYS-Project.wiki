| Requirement | Description | Test| 
|-------------|-------------|-----|
| 1. Redundant AD Infrastructure          |Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.| [[ dc1 Documentation ]] and [[ dc2 documentation ]]
| 2. DHCP | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | [[dhcp1 Documentation]] and [[dhcp2 Documentation]]
| 3. Ansible Interactive |MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.| [[ mgmt02 documentation ]]
| 4. Util and Ansible Deploy | Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util using an Ansible playbook.| [[mgmt02 Documentation]] and [[util Documentation]]
| 5. AD infrastructure |MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all windows systems to the domain and at least one of your Linux systems.|  [[mgmt01 Documentation]]
| 6. Group Sudo | Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).| [[mgmt01 Documentation]] and [[util Documentation]]
| 7. Docker Wiki |Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)| [[docker Documentation]]
| 8. GPO RDP | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [[mgmt01 Documentation]]
| 9. GPO Wallpaper | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | [[mgmt01 Documentation]]
| 10. Profiles and Shares on DFS | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [[mgmt01 Documentation]]
| 11. apt | Use Ansible to install an apt-package.
| 12. yum | Use Ansible to install a yum package.
| 13. Linux Local | Use Ansible to add a new Linux local user can be an SSH user or one with a password.
| 14. Domain User | Use Ansible to add a new Windows domain user.
| 15. Tech Journal | Document Build and Config for the systems and their services. Any relevant config should be in your repo and linked to appropriately from your Wiki. Docker, DHCPx, DCx, MGMT2, DFSx and Util
| 16. Demo | A professional demonstration using the screencasting software of your choice. You will need to experiment with this to determine the best way to present and capture as a remote team. Recording a google meet might be the most straight forward. Negative points will be assessed for a sloppy presentation.