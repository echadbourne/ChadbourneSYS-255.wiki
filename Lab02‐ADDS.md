In this lab we set up an Active Directory server. Configuration details are below.

## Initial Setup

Like any new box, at first I needed to do the initial setup for the computer. This involved cabling the box correctly (to my LAN) and starting it up, changing the name of the device, then setting up a new Local Admin Account and changing the password for the original Admin account. After that I verified that it connected to the internet (and had to troubleshoot the firewall when it didn't) and once there was connectivity, I could move on!

From there I pinned a few useful applications to the dock, and started making my new ad01-elizabeth into an Active Directory.

## Making the box into a DNS server

I opened up Server Manager, and after verifying that the IP information for the Local Server was correct, started the AD DS installation. I had to select "Add Roles and Features" and select Active Directory Domain Services as the things I wanted to install. After moving through the rest of the prompts, keeping them default, I selected the "restart destination server" option, then hit install.

Once that had installed I could select "promote this server to a domain controller" and in the Deployment Configuration box that came up finish setting up the server. I selected "add a new forest" and made the domain name "elizabeth.local," then set a DSRM password in case something goes wrong. 