Welcome to the webworld wiki!

### How to login to the server?
Use putty, with the IP from Contabo.

### How to setup users on linux system?
See [here](https://stackoverflow.com/questions/38288/how-do-i-add-a-user-in-ubuntu). Perform the following steps

```bash
$ sudo useradd -m sander
$ sudo passwd sander
$ sudo usermod -s /bin/bash sander
$ sudo adduser sander sudo
$ su - sander
$ whoami
```
Note that you can not use `sudo` for an account that has not been added to the sudoers group. Next, we set up a group for shared folder permissions
```bash
$ sudo groupadd builders
$ sudo usermod -a -G builders sander
```
Each file and directory has an owner and a group, for which the permissions can be set. The owner is the first name in the `ll` output, and the group the second. The group permissions hold for all group members. The members in each group can be found in `/etc/group`.

### How do I setup the production enviroment up on the server
```bash
$ sudo apt install apache2
```

### Next steps
* Bast practice web security
* Create github account for server, and clone repo
* Setup rights for /var/www/html

