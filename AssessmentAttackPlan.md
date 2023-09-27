# Phase One
## P1 Useful Links

[Default Passwords](https://champlain.instructure.com/courses/2088240/pages/sys-255-default-passwords)

[Lab01](https://docs.google.com/document/d/1-XcJ2gEjgBkTEluPB4NYKCjHchag2m1UZANIAqLSLMU/edit?usp=sharing)

[[Lab01 Tech Journal|Lab01VirtualEnvironment]]

## First Steps

Initial Snapshot
### Cable all of the boxes properly
 - Firewall - Network Adapter 1 WAN, Network Adapter 2 LAN
 - Everything else LAN

## Firewall Initial Setup

Username: admin

Password: pfsense

1. IP Information 
 - Steps 1 and 2 of Lab01
 - em0 = WAN, Upstream Gateway is 10.0.17.2, IP address is 10.0.17.102
 - em1 = LAN, IP address is 10.0.5.2

*Hostname and admin password will be set after wks01 is set up*

## Windows Workstation Setup

Username: champuser

Password: Ch@mpl@1n!22

1. Change champuser password
 - Settings > Accounts > Sign in Options
 - Password, Change

2. Hostname 
 - Properties of "This PC"
 - Change Settings
 - Rename to wks01-elizabeth

3. New Admin Account

[Making a new Admin Account Windows](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit?usp=sharing)

 - lusrmgr.msc
 - elizabeth.chadbourne-loc (New Local Admin Account)
 - Password never expires
 - WKS01-ELIZABETH\Administrators

*Logout and login again*

4. IP Information
 - IP address 10.0.5.100
 - Default Gateway 10.0.5.2
 - DNS 10.0.5.2

## Finish Firewall Setup

1. Go to 10.0.5.2 in a browser
 - Login is admin and pfsense
2. General Information
 - fw01-elizabeth
 - elizabeth.local
 - Primary DNS 8.8.8.8
3. Configure WAN Interface
 - RFC1918 Networks: Uncheck "Block private networks from entering via WAN"
4. Set Root Password

*Check Connectivity for WKS01*

*Phase 1 Complete, snapshot and go take a break!*

# Phase 2 - AD and DNS, DHCP
## P2 Useful Links

[Lab 02](https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit?usp=sharing)

[[Lab02 Tech Journal|Lab02ADDS]]