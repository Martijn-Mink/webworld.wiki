Welcome to the webworld wiki!

# How to setup users on linux system

See [here](https://stackoverflow.com/questions/38288/how-do-i-add-a-user-in-ubuntu). Perform the following steps

```bash
$ sudo useradd -m myuser
$ sudo passwd myuser
$ sudo usermod -s /bin/bash myuser
```