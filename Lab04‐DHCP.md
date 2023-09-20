### Notes from Beginning

From now on we are remote-ing into the dhcp server, I used ssh in Windows Powershell. There is also the option to use PuTTY, which I have also installed as an alternative.

## Installing DHCP Service

After remote connecting to the DHCP01 box, I started by establishing where and who I am with the `pwd`, `hostname`, and `whoami` commands. Then, I began the installation of the DHCP service with this command:

`sudo yum install dhcp`

After the installation was complete, I needed to get into the configuration file, like so: `vi /etc/dhcp/dhcpd.conf`. From here I needed to figure out how to edit the document using Vim. I used `a` to append text after the cursor, which I moved to the end of the document using the arrow keys. You can also use `i` to insert text. Then I used `ZZ` to save and exit the document. At this point it was time to move in to starting the services.

## Starting DHCP Services

"systemctl" is what you use to start, stop, and check the status of services. We use it for dhcp below.

Start dhcp with the following command:

`systemctl start dhcpd`
 - The "d" stands for Daemon which in Linux means service

Check it's status: `systemctl status dhcpd`

!!! If you do not enable a service to start on boot it will fail when you reboot the device. To enable dhcp to start on boot use the command `systemctl enable dhcp`

## Configuring the Firewall for DHCP requests

`firewall-cmd --list-all` - Shows the default firewall that allows dhcpv6-client and ssh.

Adding the dhcp service to the firewall:
 - `firewall-cmd --add-service=dhcp --permanent`

(The --permanent tag makes it so this new thing "sticks" after a reboot)

Reload by using the --reload tag: `firewall-cmd --reload`

We have now added "dhcp" to the list of services allowed

## Configuring WKS01 for DHCP

To configure wks01 to use DHCP you go into the IPv4 properties and change both of the selections to "Obtain Automatically," this will send a request to the DHCP server for an automatically assigned IP address and DNS server.

### wks01 dhcp-related commands:
 - You can see the IP configuration with `ipconfig /all`
 - You can drop the lease on dhcp acquired IP information with `ipconfig /release`
 - You can get/renew dhcp ip information with `ipconfig /renew`

## Other DHCP Stuff

### Lease Time Commands
*The numbers for these commands are in seconds (ie a default lease time of 60 is one minute)*
 - `default-lease-time [time]` - sets the default lease time
 - `max-lease-time [time]` - sets the maximum lease time