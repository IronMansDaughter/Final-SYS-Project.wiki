# User Configuration

`Steps:`

When turning on your machine it will ask you do create a password for the built in administrator.

Once you do that you will use that account to set everything else up

# Address Configuration

Use the gui and click on the network symbol in the bottom right of the screen

Select your network and go into ipv4 properties/settings

Change the addresses and DNS servers

Your settings should look like this:

![image](https://user-images.githubusercontent.com/90567442/229220258-0c821d0c-62fc-4fcc-b3ca-13c657a7e9af.png)

# Adding Active Directory

- Right click on all servers and click add a server -> then DNS lookup your DC server ip address -> then add the server 

- To fix the Kerberos error just right click on the server and select manage as and then input your user and the password and then the server should come online

- Also don't forget to install the tools and features on management like AD tools, etc.

# Configuring DNS Records

Steps:

- Right click on DNS on the left side menu bar and the select DNS manager

- Once inside the DNS manager navigate to the forward look up zone and start adding AAA records for all your boxes

- Then create a reverse zone and then create all the PTR records

The forward zone records should look something like this:

![image](https://user-images.githubusercontent.com/90567442/229225594-b2ed43ea-8f96-4a5e-8959-55cd3c6af69c.png)

The reverse zone should look something like this:

![image](https://user-images.githubusercontent.com/90567442/229225686-de66dc9f-ba67-4e1d-81db-5ede1d5ecef1.png)

# How to Configure Wallpaper GPO through Mgmt1:

`Setting up the shared folder with your wallpaper:`

Step 1: Nagivate your way into File Explorer -> then click on "This PC" -> create a new folder and name it "NewWallpaper"

![image](https://user-images.githubusercontent.com/90567442/231050486-433e408c-6e0a-4241-b651-f754089e1ba0.png)

Step 2: Paste in the photo that you want as your corperate wallpaper into the newly created foler and then name it "GPOWallpaper"

![image](https://user-images.githubusercontent.com/90567442/231050615-e4305c58-ca72-4557-a43c-1616425f3d15.png)

Step 3: Once you've placed the image in the folder, exit the folder and then right click on the "NewWallpaper" folder and select properties

![image](https://user-images.githubusercontent.com/90567442/231050813-cd67eef3-d3c6-43c1-a851-0d8a04b03f25.png)

Step 4: Click on the sharing tab -> click Advanced Sharing

![image](https://user-images.githubusercontent.com/90567442/231050883-11dd4d06-6f2d-4ef8-8581-ad9863222e7c.png)

Step 5: Click share this folder -> set the share name as NewWallpaper -> and then click ok

![image](https://user-images.githubusercontent.com/90567442/231050930-5cb61838-e997-43bb-813c-2f54b65b94c1.png)

Step 6: Once you click ok, you should see the Network path is now set to: \\MGMT1\NewWallpaper

![image](https://user-images.githubusercontent.com/90567442/231050973-968db889-21c1-4b64-871a-385c60ac1049.png)

`Setting GPO:`

Step 1: Navigate to Group Policy Managemnet -> right click on sys265.local -> select "Create a GPO in this domain, and Link it here..."

![image](https://user-images.githubusercontent.com/90567442/231050334-491dcc8a-630b-490f-994d-ddd0a82f2494.png)

Step 2: Name the new GPO "NWallpaper" -> click ok

![image](https://user-images.githubusercontent.com/90567442/231050412-b10d7bf5-4960-404d-bb11-b4f2db9ba8dd.png)

Step 3: Your new GPO should now be created

![image](https://user-images.githubusercontent.com/90567442/231050024-511d463f-65ed-43b8-b0d5-dfaf41d3f249.png)

Step 4: Now right click on "NWallpaper" -> click edit

![image](https://user-images.githubusercontent.com/90567442/231050257-c88c070a-4070-473b-883f-81d2fe475e0d.png)

Step 5: Click on User Configuration -> click Polices -> click Administrative Templates:... -> click Desktop -> and then click on Desktop Wallpaper on the main panel

![image](https://user-images.githubusercontent.com/90567442/231050120-fc26c1d4-5758-4f7b-a143-2b71f5b726e4.png)

Step 6: Once the new window opens -> click Enabled -> then type in the Wallpaper Name box: "\\MGMT1\NewWallpaper\GPOWallpaper" -> then select "fill" in the Wallpaper Style option

![image](https://user-images.githubusercontent.com/90567442/231050202-9a77c1f9-2913-412f-89ea-c2c33e96c706.png)

Step 7: Click Apply and then ok 

Step 8: Close the Group Policy Management Editor and link the GPO to the appropriate organizational unit (OU) that contains the user accounts that you want to apply the wallpaper to. 

Step 9: Wait for the group policy to propagate to the client computers, or force the update by running "gpupdate /force" on the client computers.


# How to Configure a GPO for Remote Desktop

Step 1: Navigate to Group Policy Managemnet -> right click on sys265.local -> select "Create a GPO in this domain, and Link it here..."

![image](https://user-images.githubusercontent.com/90567442/233138036-dbdf9d85-b4e7-441f-884f-4b75ca2af886.png)

Step 2: Name the new GPO "Remote Desktop Policy" -> click ok

![image](https://user-images.githubusercontent.com/90567442/233138422-fa97c11e-30b2-4c9f-8a34-6e758a3aebf3.png)

Step 3: Right-click on the new GPO and select "Edit" to open the Group Policy Editor.

![image](https://user-images.githubusercontent.com/90567442/233138808-2b9c53c9-12b8-44da-9f51-89c9384d58e4.png)

Step 4: Navigate to Computer Configuration > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections. Double-click on "Allow users to connect remotely using Remote Desktop Services" policy.

![image](https://user-images.githubusercontent.com/90567442/233139329-2377c3a4-099a-49de-b13d-e0631801143a.png)
![image](https://user-images.githubusercontent.com/90567442/233139822-b1c386a9-5ef5-4718-88c2-c1ee9af0c48d.png)

Step 5: Select the "Enabled" option, and then click on "Show" under "Options." -> In the "Show Contents" dialog box, select the "Add" button and add the user or group that should be allowed to connect remotely. -> Click OK to save the changes and close the dialog boxes. -> Close the Group Policy Editor and link the GPO to the appropriate OU or domain. -> Restart the computers you applied the GPO to and now you should be able to remote desktop between the computers.

`Trouble-shooting:`

`Change Firewall Settings`

Step 1: Type allow an app through windows firewall in the search box and then click the best match one.

Step 2: Click Change settings on the top right corner.

Step 3: Find Remote Desktop and then check the box under the Private tab. Click OK to save changes.

![image](https://user-images.githubusercontent.com/90567442/233142012-56e5bf0f-f55b-4bcb-9756-256b9e2385ee.png)

Step 4: The GPO should now be in affect and the wallpaper should work.

`Allow Remote Desktop Connections If Not Allowed to Computer`

Step 1: Press the Win key and the I key at the same time to open Settings.

Step 2: Click Update & Security and then go to the For developers section.

Step 3: Find Change settings to allow remote connections to this computer in the right panel and then click Show settings next to it.

Step 4: Click on the Remote tab

Step 5: Check the box next to Allow Remote Assistance Connections to this Computer. Click Apply and OK to save changes.

![image](https://user-images.githubusercontent.com/90567442/233143233-5d5958fd-90d0-41eb-a835-a641dadb8539.png)

Step 6: The Remote desktop issue should be fixed now and the GPO can take place

# Setting up dfs1 share:

# Installing roles and features for dfs on mgmt1:

Step 1: Navigate yourself to the server manger and then goes to the add roles and features wizard -> once there select the dfs1 as your server and then in server roles, Select DFS Replication and DFS Namespaces under File and Storage Services and File and iSCSl Services -> also install DFS Management Tools

![image](https://user-images.githubusercontent.com/90567442/231238764-cb7f23e9-16fd-417f-a16b-15c84c7ae95a.png)

Step 2: After all of that, the installation should show that both DFS Namespaces and Replication have successfully installed, as well as DFS Management Tools

![image](https://user-images.githubusercontent.com/90567442/231236364-11efece8-5838-4c05-9ca4-ab2e466e2e9d.png)

Step 3: Open up the DFS manager -> create a Namespaces -> then type mgmt1 into the server section and click next

![image](https://user-images.githubusercontent.com/90567442/231237066-f36a5e81-2ea4-4bdf-846f-5799e21b736f.png)

Step 4: In the Namespace Name and Settings option -> create a new share and name the share "dfsshare" -> slecect edit settings

Step 5: In the edit settings pop up, write mgmt1 in the namespace server box, then select dfsshare as the shared folder and take note of the local path -> select the "All users have read and write permissions" option

![image](https://user-images.githubusercontent.com/90567442/231237392-1ebc1b09-80d3-4aac-a6d0-db3b466e6169.png)

Step 6: click next and then in the Namespace Type should be set to "Domain-based namespace" and take note of the path -> click next

![image](https://user-images.githubusercontent.com/90567442/231237528-6081ec09-34db-40ad-a64d-b9ff7563c306.png)

Step 7: Under DFS Management you should now see that under the Namespaces tab there is one called \\sys265.local\dfsshare and it should be enabled

![image](https://user-images.githubusercontent.com/90567442/231237746-03527a0d-e078-4b23-974a-3ff679e0f0cc.png)

Step 8: Click New Folder... and then name it "SYS-265 Final" and add the targets "\\dfs1.sys265.local\dfs1"  and "\\dfs2.sys265.local\dfs2" -> then click add

![image](https://user-images.githubusercontent.com/90567442/231238305-a1b520e3-7087-49cd-b4ad-c8ac74e468fb.png)

Step 9: You should see the following pop up and then click yes

![image](https://user-images.githubusercontent.com/90567442/231238408-b6ab4c7b-5106-443a-b955-302d3181ab03.png)

Step 10: Next go to the "Replicate Folder Wizard" then in the Replication group name box, it should be sys265.local'dfsshare'sys265Final and the folder name should say "SYS 265 Final"

![image](https://user-images.githubusercontent.com/90567442/231239568-7695d559-47a5-4b79-8e35-ab2020d39d03.png)

Step 11: Your Replication Eligibility should now look like the following:

![image](https://user-images.githubusercontent.com/90567442/231239655-368ee9c7-1ad5-45d4-bbe7-e84159e0e31c.png)

Step 12: When selecting your Primary member, you should select DFS1 and select Full mesh

![image](https://user-images.githubusercontent.com/90567442/231239728-61b3d706-0c15-48e5-a8c5-3d6bd5bc0894.png)

![image](https://user-images.githubusercontent.com/90567442/231239827-d3042762-7c75-4909-8e30-ebb6e0cc8a1c.png)

Step 13: Under Confirmation you should see that everything says "Success"

![image](https://user-images.githubusercontent.com/90567442/231240062-d90e95ec-f8a5-4410-8a61-aab84579966d.png)

Step 14: In DFS Management under Replication you should now see "sys265.local\dfsshare\sys-265final"

![image](https://user-images.githubusercontent.com/90567442/231240174-eb2a01de-c4f7-44b4-b636-753f0c45ef15.png)

# Adding User Profiles and Home Directories

`Configure the Group Policy:`

Step 1: Create a GPO and then open the Group Policy Management Editor.

Step 2: Navigate to the policy setting "User Configuration > Policies > Windows Settings > Folder Redirection."

![image](https://user-images.githubusercontent.com/90567442/234713894-f42b267d-e708-4f4f-97bd-bd78812fead2.png)

Step 3: Right-click the "Documents" folder and select "Properties." -> In the "Target" tab, select "Redirect to the following location."

Step 4: Enter the UNC path to the DFS share as the target path. For example, \\dfs1.sys265.local\dfs1

Step 5: Check "Create a folder for each user under the root path."

![image](https://user-images.githubusercontent.com/90567442/234713715-dc27b59d-df4b-4e21-a0d9-a23520b19f05.png)

Step 6: Repeat steps 3-5 for other folders such as Desktop, Downloads, Favorites, etc.

Step 7: After applying all these changes, close out of your tabs. -> then link that GPO to the correct OUI that has the right users in it. It should look like the images below and say enabled.

![image](https://user-images.githubusercontent.com/90567442/234714275-565af91b-2f38-4cff-930a-17981573480d.png)

![image](https://user-images.githubusercontent.com/90567442/234714371-ab5d6ccd-13ca-4bd6-a6d9-b40f6b79195b.png)

Step 8: Apply the Group Policy by going onto the correct accounts on w1 and w2 and then open PowerShell with admin privileges. -> Complete the GPO update by using the command, "gpupdate /force". Then the computer will ask you if it can logoff, say yes. 

Step 9: Log back in and go to file explorer -> right click a folder like desktop and you should see that the path will now point to the dfs share. You should also see the at the bottom on file explorer once you click on a folder you will see "State: Online" which signifies that it is connected to the dfs share. 

![image](https://user-images.githubusercontent.com/90567442/234714552-7b7a2209-2356-4945-b4e2-b8370f10442d.png)

Step 10: Another form of verification is to see the user profiles and directories on the dfsshare "Explorer". -> Here you can actually see the user's directories and their folder's and you can have access to whatever is in those folder.

![image](https://user-images.githubusercontent.com/90567442/234714622-d645de16-f561-4b68-92b3-5019247e1ab9.png)

Step 11: It should be noted that you need to make should the security privilege's are set correctly so the users have access to the dfs share and so the user that you are using on mgmt1 can see and access what is inside the user's directory folder on the dfs share "Explorer". 

# Add linux-admins security group & user. 

1. Open server manager
2. Open Tools>Active Directory Users and Computers
3. Navigate to users
4. Add the user `linuxadmin`
5. Add the security group `linux-admins`
6. Add linuxadmin to linux-admins group (go to properties tab of linux-admins group)
