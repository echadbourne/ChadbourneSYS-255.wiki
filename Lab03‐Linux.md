## Prep

As with any new box there is an initial setup. This starts at the most basic level with cabling the box to my LAN, and powering it on. From there I needed to figure out how to set up the IP information, reset the hostname, add in a search domain, and make my own admin user account/reset the root user password.

This was done with the use of the **nmtui** application, where I was easily able to change the IP address and netmask, the gateway address, the DNS, the search domain, and even the hostname. (I activated this application by typing in `nmtui` after logging into the root user account)

Of note: I used the `ifconfig` command to check the IP information, and the command `systemctl restart network` to make sure the new IP information was properly inputted. 

To make a new user I needed to use the `useradd` command to make a new user, like so:

`useradd elizabeth.chadbourne`

And set a password for the new account:

`passwd elizabeth.chadbourne`

And finally, I added this new user to the admin (or wheel) account group:

`usermod -aG wheel elizabeth.chadbourne`
 - (this literally means, usermod, append to Group wheel)

Another note, in order to run commands as a "sudo" (switch user do, switches user to root) you would need to do this once logged into the named user account (not the root account):

`sudo -i` and enter password

### Networking Test

After getting everything set up it was necessary to double check that the device could ping other devices and a website, so I checked and was able to successfully ping google.com, ad01-elizabeth, and fw01-elizabeth.