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

## Building Zbox

1.Clone the Zbox Repository using the command

```
git clone https://github.com/0chain/zboxcli.git
```

2.Navigate into zboxcli directory using

```
cd zboxcli
```

3.Use the make install command to compile the source code .

```
make install
```

This might take a couple of minutes. Sample output after completion of make command

![img](https://gblobscdn.gitbook.com/assets%2F-MWVCk1eOhyqygYbBmaW%2F-MYCmSw9Rdkgr7kTQgkv%2F-MYCnPdUoz8HEal_FVIK%2Fzboxmake%20install.JPG?alt=media&token=861f7eba-40e8-4dfa-b9d5-bd8ee5434e77)

## Configure Zbox network

Configuration for the 0chain network by default is stored in `network/one.yaml` file of the zbox github repo which we will copy to a new `config.yaml` file in our local system . The config.yaml file and all the other Zbox component information will be stored in a  `.zcn` folder located in the home directory of the file system.

1.Make a new .zcn folder in the home Linux directory using

```
mkdir $HOME/.zcn
```

\2. Copy the content from one.yaml to a new config.yaml file using

```
cp network/one.yaml $HOME/.zcn/config.yaml
```

\3. To verify whether the config.yaml exists and network configuration is stored properly. Check the config.yaml details using the command

```
nano config.yaml
```

Response :

```
---
block_worker: https://one.devnet-0chain.net/dns
signature_scheme: bls0chain
min_submit: 50
min_confirmation: 50
confirmation_chain_length: 3
max_txn_query: 5
query_sleep_time: 5
# # OPTIONAL - Uncomment to use/ Add more if you want
# preferred_blobbers:
#   - http://one.devnet-0chain.net:31051
#   - http://one.devnet-0chain.net:31052
```

## Change Zbox network 

1. Open the `config.yaml`  file located at `$HOME/.zcn` path of your system. The `config.yaml` file contents should be similar to the code snippet below :

```
---
block_worker: https://one.devnet-0chain.net/dns
signature_scheme: bls0chain
min_submit: 50
min_confirmation: 50
confirmation_chain_length: 3
max_txn_query: 5
query_sleep_time: 5
# # OPTIONAL - Uncomment to use/ Add more if you want
# preferred_blobbers:
#   - http://one.devnet-0chain.net:31051
#   - http://one.devnet-0chain.net:31052
#   - http://one.devnet-0chain.net:31053
```

Zbox connects to the 0Chain network using the `block_worker` field. These network details are automatically fetched from the blockWorker's network API. Preferred Blobbers are also present which you can uncomment for using specified storage providers for handling your files.

2. Change the `block_worker` field for the desired network. In this case we will change it to `beta.0chain.net`. After changes it should look similar to the file below:

```
---
block_worker: https://beta.0chain.net/dns
signature_scheme: bls0chain
min_submit: 50
min_confirmation: 50
confirmation_chain_length: 3
max_txn_query: 5
query_sleep_time: 5
# # OPTIONAL - Uncomment to use/ Add more if you want
# preferred_blobbers:
#   - http://beta.0chain.net:31051
#   - http://beta.0chain.net:31052
#   - http://beta.0chain.net:31053   
```

## Starting Zbox

Start the Zbox by navigating back to the zboxcli directory using

```
cd zboxcli
```

and type

```
./zbox
```

On a successful run you will see a help section.