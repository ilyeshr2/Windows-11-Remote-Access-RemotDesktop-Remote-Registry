<img width="1027" height="843" alt="image" src="https://github.com/user-attachments/assets/383d747a-f473-41fa-8456-d51631b85862" /><h1>Overview: Lab 8 Windows 10 Remote Access: Remote Desktop, Remote Registry</h1>

This section of the home lab documentation we will set up and use **Remote Desktop** and **Remote Registry** for remote access to a **Windows 11** machine in a VirtualBox environment. 

<h2>Objectives</h2>

The project covers the steps for enabling, configuring, and troubleshooting remote access services to allow users and administrators to connect to and manage a Windows 11 PC remotely. 

<h2>Documentation</h2>


In this home lab, we will focus on using Windows 11 Remote Management, Remote Registry, Remote Desktop, and accessing C$. Let's begin by enabling Windows 11 Remote Desktop Services on Desktop01 for Bob. On Desktop01, open File Explorer, right-click on "This PC," and select "Advanced System Settings." Next, use your Helpdesk administrative permissions to enable "Allow Remote Connections" and click on "Select Users" to add the necessary users.


 1. <p align="center">
   <img src="media-lab7/1.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Select “Add” then add Helpdesk then select “OK” then “Apply”.

 2. <p align="center">
   <img src="media-lab7/2.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now that Remote Desktop is enabled, let's switch to the Helpdesk account. Search for "Remote Desktop Connection" in the Windows search bar and open the application. In the "Computer" field, type "Desktop2" and log in using your Helpdesk credentials. Once the remote session is active, you can select "Yes" to disconnect Bob's session, allowing you to log in to Desktop2 under the Helpdesk account.

 3. <p align="center">
   <img src="media-lab7/3.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>
 4. <p align="center">
   <img src="media-lab7/4.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Next, let's show how to determine shared drives. On Desktop2, open Command Prompt (CMD) and type net use. This will display a list of all the network drives currently mapped to the system.

 5. <p align="center">
   <img src="media-lab7/5.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Another way to determine shared drives is to search for "Services" in the Windows search bar and run it as Administrator. Use Helpdesk credentials to bypass. In the Services window, search for "Remote Registry," right-click on it, and select "Properties." Change the "Startup type" from "Disabled" to "Automatic," then click "Apply" and "OK." After that, click "Start" to enable the Remote Registry service. This will allow access to registry information, including shared drives.

 6. <p align="center">
   <img src="media-lab7/6.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now lets go to our Server2022 account, search up “Registry Editor”
Select File on the top left → Connect Network Registry → then search “Desktop2” then “OK”.

 7. <p align="center">
   <img src="media-lab7/6.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>
