# Configuration

`Steps:`

- sconfig

- Select 8 -> then select 1 -> then select 1 -> now input your ip address(172.16.1.6) and subnet(255.255.255.0)

- Next select 2 and input DNS server address(172.16.1.12) and then input address for alternate DNS server(172.16.1.13).

- Then select 4 to return to the main menu and then select 1 to set the domain(sys265.local) -> enter the user(sys265.local\Administrator) and then enter your top secret password.

- When the computer asks if you want to change your computer's name become restarting, say yes and change the name to dfs1 -> then enter the user(sys265.local\Administrator)now you can restart the computer when prompted to.

`Adding the server to server manager`

- Navigate to management1 and add the server by right clicking all servers on the left side menu bar ->then dns lookup dfs1 and add the server

- In order to fix the Kerberos error, right click the server and hit "manage as" then input the domain user(sys265.local\Administrator) and the password

- The error should go away and the dfs1 server should be online now

# Setting up dfs1 share:

# Installing roles and features for dfs on mgmt1:

Pictures for later 

adding dfs roles to dfs1

![image](https://user-images.githubusercontent.com/90567442/231238764-cb7f23e9-16fd-417f-a16b-15c84c7ae95a.png)


![image](https://user-images.githubusercontent.com/90567442/231236364-11efece8-5838-4c05-9ca4-ab2e466e2e9d.png)

![image](https://user-images.githubusercontent.com/90567442/231237066-f36a5e81-2ea4-4bdf-846f-5799e21b736f.png)

![image](https://user-images.githubusercontent.com/90567442/231237392-1ebc1b09-80d3-4aac-a6d0-db3b466e6169.png)

![image](https://user-images.githubusercontent.com/90567442/231237528-6081ec09-34db-40ad-a64d-b9ff7563c306.png)

![image](https://user-images.githubusercontent.com/90567442/231237746-03527a0d-e078-4b23-974a-3ff679e0f0cc.png)

![image](https://user-images.githubusercontent.com/90567442/231238305-a1b520e3-7087-49cd-b4ad-c8ac74e468fb.png)

![image](https://user-images.githubusercontent.com/90567442/231238408-b6ab4c7b-5106-443a-b955-302d3181ab03.png)

![image](https://user-images.githubusercontent.com/90567442/231239568-7695d559-47a5-4b79-8e35-ab2020d39d03.png)

![image](https://user-images.githubusercontent.com/90567442/231239655-368ee9c7-1ad5-45d4-bbe7-e84159e0e31c.png)

![image](https://user-images.githubusercontent.com/90567442/231239728-61b3d706-0c15-48e5-a8c5-3d6bd5bc0894.png)

![image](https://user-images.githubusercontent.com/90567442/231239827-d3042762-7c75-4909-8e30-ebb6e0cc8a1c.png)

![image](https://user-images.githubusercontent.com/90567442/231240062-d90e95ec-f8a5-4410-8a61-aab84579966d.png)

![image](https://user-images.githubusercontent.com/90567442/231240174-eb2a01de-c4f7-44b4-b636-753f0c45ef15.png)
