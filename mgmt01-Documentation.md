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

Step 2: Name the new GPO "NWallpaper -> click ok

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

