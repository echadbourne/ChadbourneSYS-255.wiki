## Securing SSH
After some searching on DuckDuckGo I found a website that told me that I needed to edit a parameter in the sshd_config file. So I opened it like so:

`sudo nano /etc/ssh/sshd_config`

and changed the `permit root login` parameter to say "no" instead of "yes"