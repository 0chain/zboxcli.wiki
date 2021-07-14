## System requirements

To properly build components, you must have a machine setup with the following requirements:‌

- Windows, Linux, Mac OS (Linux with ubuntu 18.04 preferred)
- 2 vCPU, 4 Gb Memory at minimum
- 20 GB of space to store the Zbox build components. ‌

We will be building and describing Zbox CLI capabilities on Ubuntu Linux.

So If you want to build Zbox CLI on other platforms. Follow this guide for [Windows](https://github.com/0chain/zboxcli/wiki/Build-Windows) and [other Platforms](https://github.com/0chain/zboxcli/wiki/Alternative-Platform-Builds) .



## System Dependencies

Installing and running the Zbox requires deployment-specific dependencies to be preinstalled‌

### GoLang Binaries

Linux built-in Wget tool is used to fetch the golang archive from the google server using the command

```
wget https://dl.google.com/go/go1.13.linux-amd64.tar.gz
```

Tar command is used to extract the group of files into a usr/local directory

```
tar -C /usr/local -xzf go1.13.linux-amd64.tar.gz
```

Original Archive is removed using

```
rm go1.13.linux-amd64.tar.gz
```

Path Variable is set to usr/local directory using

```
export PATH=$PATH:/usr/local/go/bin
```

### Build-Essential

The build**-**essential package is required to build and make the Zbox application. It includes the necessary GCC/g++ compilers and other essential critical libraries and utilities.

Run apt update command to update the packages

```
sudo apt update
```

Get Build-essential package

```
sudo apt-get install build-essential
```

### Git

Git is required to retrieve and clone the Zbox repository. Install Git by using the command

```
sudo apt install git
```

‌

## 