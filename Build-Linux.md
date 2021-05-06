## Build zbox on Linux

Installing and running the Zbox in Linux requires deployment-specific dependencies to be preinstalled‌ for different distros.

## For Ubuntu 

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

The build-essential package is required to build and make a Zbox application. It includes the necessary GCC/g++ compilers and other essential critical libraries and utilities.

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

## For RHEL7+ e.g. Centos 7
Use the yum package manager to install all the below dependencies before building zbox.

    yum update -y
    yum install -y openssl-devel
    yum groupinstall -y "Development Tools"
    yum install -y git
    yum install -y wget
    yum install -y make
    yum install -y g++

## Building and Starting Zbox

1. Clone the zboxcli Repository using the command

```
git clone https://github.com/0chain/zboxcli.git
```

2. Navigate into zboxcli directory using

```
cd zboxcli
```

3. Use the make install command to compile the source code.

```
make install
```

This might take a couple of minutes. 

4. Now Connect the Zbox to the 0Chain network
Configuration for the 0chain network by default is stored in `network/one.yaml` file which we will copy to a new `config.yaml` file .The config.yaml file and all the other Zbox component information will be stored in a new `zcn` folder located in home directory  of file system

Make a new zcn folder in the home Linux directory using

```
mkdir $HOME/.zcn
```

`.zcn`  is used to denote a hidden folder 

Copy the content from one.yaml to a new config.yaml file using

```
cp network/one.yaml $HOME/.zcn/config.yaml
```
5. Start the Zbox by typing

```
./zbox
```
On a successful run, you will see a help section.