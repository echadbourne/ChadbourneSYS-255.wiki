## Setup

Basic Configuration:
 - clone1: 10.0.5.70
 - clone2: 10.0.5.71
 - clone3: 10.0.5.72

## PSSH

*Make sure to do this with your named user and NOT root!*

Install epel-release and pssh
 - `yum install epel-release pssh -y`

Make a keypair with `ssh-keygen`
 - Passphrase is located in password vault (not default)

Copy the key to clone2 and clone3 with `ssh-copy-id elizabeth.chadbourne@clone2`/@clone 3
 - Log in with ssh to check that it worked

## SSH Agent

You can cache the password using ssh-agent

*Note: for this section only, apostrophes (') will represent back-ticks (`)

`
