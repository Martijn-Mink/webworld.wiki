Welcome to the webworld wiki!

### How to login to the server?
On Windows use Putty, with the IP from Contabo. Note that we port for ssh different from 22. Consider using [SuperPutty](https://github.com/jimradford/superputty/releases), which has tabs and supports screen splitting. 

### How to setup users on linux system?
See [here](https://stackoverflow.com/questions/38288/how-do-i-add-a-user-in-ubuntu). Perform the following steps

```bash
$ sudo useradd -m sander
$ sudo passwd sander
$ sudo usermod -s /bin/bash sander
$ sudo usermod -a -G sudo sander
$ sudo usermod -a -G adm sander  # Admin group, for viewing some log files in /var/log.
$ su - sander
$ whoami
$ groups
```
Note that you can not use `sudo` for an account that has not been added to the sudoers group. Next, we set up a group for shared directory permissions
```bash
$ sudo groupadd builders
$ sudo usermod -a -G builders sander
```
Each file and directory has an owner and a group, for which the permissions can be set. The owner is the first name in the `ll` output, and the group the second. The group permissions hold for all group members. The members in each group can be found in `/etc/group`.

### How to setup a shared www directory?
See also [here](https://askubuntu.com/questions/162866/correct-permissions-for-var-www-and-wordpress). We want to have a directories where multiple users have read, write and execute rights. First, we need to create a group with those users. This is the `builders` groups, see above. Then, we need to change to group of all files and directories in `/var/www` to the builders group
```bash
$ sudo chgrp -R builders /var/www
```
For non-executable files the mode should be 664 or `rw-rw-r--`, for executable files the mode should be 774 or `rwxrwxr--`, and for directories 775 or `rwxrwxr-x`. Set the group mode for the directories to `rwxs`, i.e., set an additional `s`. Here, `x` is needed to search the directory, and `s` is needed so that new files and directories have the same permissions.
```bash
$ find /var/www -type d | sudo xargs chmod g=rwxs
```

### How do I setup the enviroment up on the server?
```bash
$ sudo apt install apache2
$ sudo apt install git
$ mkdir /var/www/dev
$ cd /var/www/dev
$ git clone https://github.com/Martijn-Mink/webworld.git
```
Some pointers

* The git clone on the server should not be used to push changes. 
* Edit `~/.bashrc` to personal preference.

### How to automatically upgrade the server

Useful `apt` commands
* `sudo apt update` to update list of packages
* `apt list --upgradable` to see list of upgradable packages
* `sudo apt upgrade` to upgrade those packages. Rerun to see if any not upgraded.
* Those packages require restart and are upgraded with the command `sudo apt dist-upgrade`

Instead of using these commands regularly, we use unattended upgrades. See [this blog](https://blog.mafr.de/2015/02/26/ubuntu-unattended-upgrades/). 

```bash
$ sudo apt install unattended-upgrades update-notifier-common
$ sudo dpkg-reconfigure unattended-upgrades
```
Check the logs in `/var/log/unattended-upgrades/`, to see logging of unattended-upgrades. See `/etc/apt/apt.conf.d/50unattended-upgrades` for the unattended-upgrades config file. Changes that are made

* Add to `Allowed-Origins` `-updates`

### How to make ssh login secure

The server is running an ssh server. You can check this by typing `ps aux | grep sshd`. The ssh config can be found in `/etc/ssh/sshd_config`. [This link](https://askubuntu.com/questions/178016/how-do-i-keep-track-of-failed-ssh-log-in-attempts) mentions the following commands to check failed login attempts
```bash
grep sshd.*Failed /var/log/auth.log | less
```
This reveals 1 failed brute forced ssh login attempt every 5 seconds! By checking unique IP addresses, we find that on average there are 300 attempts per IP. The first steps we take are

1) Disable root login in `/etc/ssh/sshd_config`. Now, attackers do not have a default username (root) to try.
2) Change the ssh port from 22 to something non-default. This should severely lessen the amount of brute force attacks. Indeed, this leads to no brute-force attempts in the last 23 hours.

Apparently, the line 'Did not receive identification string' indicates a failed connection, which may be a port scanner. We only get those a few times per day.

### How to set up a firewall

We follow [these instructions](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-14-04). We use the instructions

```
$ sudo ufw default deny incoming
$ sudo ufw default allow outgoing
$ sudo ufw allow 22  # Replace 22 by new ssh port number
$ sudo ufw enable
$ sudo ufw status verbose
```

Note that `/etc/services` gives a mapping between services and port numbers. We should not modify the ssh port with our custom value, since this value is also used for establishing ssh connections with other parties.

Interesting links

* https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-iptables-on-ubuntu-14-04
* https://help.ubuntu.com/lts/serverguide/index.html
* https://wiki.centos.org/HowTos/Network/IPTables
* https://www.digitalocean.com/community/tutorials/iptables-essentials-common-firewall-rules-and-commands
* https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04


