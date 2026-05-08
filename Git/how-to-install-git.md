# How to install Git

https://git-scm.com/about/branching-and-merging

## Basic Installation
### Installing Git on Linux

- **RedHat / Fedora**, CentOS, AlmaLinux etc
``` bash
$ sudo dnf install git-all
```

- **Ubuntu, Debian** etc.
``` bash
$ sudo apt install git-all
```

- Arch Linux
``` bash
$ sudo pacman -S git
```


### Installing Git on MacOS

In general MacOS has pre-installed `git`. But isn't last version 


### Installing Git on Windows


1. Download https://git-scm.com/downloads/win
2. Run Install `Git-?.??.?-64-bit.exe`
	- Next->Next in the Setup Wizard

or (if you use [winget tool](https://docs.microsoft.com/en-us/windows/package-manager/winget))

``` shell
> winget install --id Git.Git -e --source winget
```
