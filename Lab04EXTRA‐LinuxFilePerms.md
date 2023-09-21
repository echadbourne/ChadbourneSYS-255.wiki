## Making New and Adding to Groups

 - `useradd [name]` - adds a user with that username
 - `passwd [username]` - changes the password of that user
 - `groupadd [name]` - makes a group with that name
 - `usermod -aG [groupname] [username]` - adds the user specified to the specified group
 - `mkdir /[name]` - makes a directory with that name

### Specifics

I made 3 new users, Fred, Bob, and Alice, and 2 new groups, Marketing and Management
 - Fred and Bob are in Marketing
 - Alice is in Management

After exploring the default permissions, I needed to change the /marketing directory to be in the Marketing group. To do this I used:

`chgrp marketing /marketing` - applies the "marketing" group to the "/marketing" directory

Then I needed to give write permission to the group for the directory, which I did with the following command:
 `chmod g+w /marketing`

To trim off the permissions of everyone else for this directory, I used the command: `chmod o-rwx /marketing` (the o means other)

To trim the read permissions of all the files in the current directory use: `chmod o-r *`

Note:
 - r - 100 - 4
 - w - 010 - 2
 - x - 001 - 1

600 = rw-------
777 = rwxrwxrwx
666 = rw-rw-rw-

`chmod -v 600 [filename]` - filename permissions changed to rw-------
`chmod u+rw,g-rwx,o-rwx [filename]` - same as previous, assuming user did not already have x perms

Stopped at 17:29 in the video