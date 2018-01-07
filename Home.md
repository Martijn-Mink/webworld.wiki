Welcome to the webworld wiki!

# How to login to the server?
Use putty, with the IP from Contabo.

## How to setup users on linux system?
See [here](https://stackoverflow.com/questions/38288/how-do-i-add-a-user-in-ubuntu). Perform the following steps

```bash
$ sudo useradd -m sander
$ sudo passwd sander
$ sudo usermod -s /bin/bash sander
$ sudo adduser sander sudo
```

### How do I setup the production enviroment up on the server
```bash
$ sudo apt install apache2
```

# Next steps
* Give users sudo rights
* Create github account for server, and clone repo

