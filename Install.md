# Brokepkg installation

> hardest has ever been, the priv esc, now is easy

## Download

You first need download the code, you can do this with git, curl, wget and others  
Here are some examples:

```bash
# Traditional method, install with git
R3tr0@broke:~$ git clone https://github.com/R3tr074/brokepkg

# Now install with wget as tarball
R3tr0@broke:~$ wget https://github.com/R3tr074/brokepkg/tarball/master -qO brokepkg.tar.gz
R3tr0@broke:~$ tar xf brokepkg.tar.gz

# And install with curl as zip
R3tr0@broke:~$ curl https://github.com/R3tr074/brokepkg/archive/master.zip -Lso brokepkg.zip
R3tr0@broke:~$ unzip brokepkg.zip
```

## Dependencies

Brokepkg uses a script to install dependencies (you can see it [here](https://github.com/R3tr074/brokepkg/blob/master/scripts/dependencies.sh)), making your life much simpler.

> The script only requires bash to be installed, it's usually installed by default, but it's good to mention

```bash
# Work to debian, fedora, centOS, arch, alpine and others
root@broke:~# make deps

# just call script (same "make deps")
root@broke:~# bash ./scripts/dependencies.sh
```

## Configuration

Similar to dependencies, Brokepkg has a script for creating its configurations (you can see it [here](https://github.com/R3tr074/brokepkg/blob/master/scripts/config.sh)), again making your life simpler.

Answer the questions and ready :D

```bash
root@broke:~# make config
▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬
,d8  b.d88b,
8888  888888
'Y888  888Y'
  'Y88  Y'   // Written by R3tr0
    'Y'
▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬

Magic value(ex: br0k3): br0k3
Magic number(ex: 1111): 1111
Magic prefix(ex: br0k3): br0k3
Active debug?(y/n): y
▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬
config.h content:
#define DEBUG
#define PREFIX "br0k3"
#define MAGIC_VALUE "br0k3"
#define MAGIC_NUMBER 1111
▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬ ▬▬▬▬▬
[+] Configurate with success
```

## Building

After setting up your configuration, just run `make` and it should build everything you need!

## Installation

After configure and build brokepkg, to load, you can run some this:

```bash
root@broke:~# make install # just call "./scripts/install.sh"
root@broke:~# insmod brokepkg.ko
```
