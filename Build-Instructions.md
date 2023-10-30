## Build zbox on Linux/Mac/Windows

### System requirements

To properly build components, you must have a Machine setup with the following requirements:

  - Linux (Ubuntu Preferred) Version: 20.04 and Above 
  - Mac(Apple Silicon or Intel) Version: Big Sur and Above 
  - Windows : Build Instructions for Windows can be found [here](https://github.com/0chain/zboxcli/wiki/Build-Windows#how-to-build-on-windows)
  - 4 vCPU, 8 Gb Memory at minimum
  - 5 GB of space minimum for zbox build components and storage allocation.

### Prerequisites

Installing and running the Zbox requires deployment-specific dependencies to be preinstalled‌

#### Go Binaries

Installation instructions for Mac, Linux can be found [here](https://go.dev/doc/install).

#### Build-Essential  (Not Required for Mac )

The build-essential package is required to build and make the Zbox application. It includes the necessary GCC/g++ compilers and other essential critical libraries and utilities.

Run apt update command to update the packages

```
sudo apt update
```

Get Build-essential package

```
sudo apt-get install build-essential
```


#### Git    (Not Required for Mac)

Git is required to retrieve and clone the Zbox repository. Install Git by using the command

```
sudo apt install git
```


### Building Zbox

1. Clone the Zbox Repository using the command

```
git clone https://github.com/0chain/zboxcli.git
```
2. Navigate into zboxcli directory using

```
cd zboxcli
```
3. Use the make install command to compile the source code .

```
make install
```

### Configure Zbox network

Configuration for the Züs network by default is stored in `network/config.yaml` file of the zbox github repo which we will copy to a new `config.yaml` file in our local system . The config.yaml file and all the other Zbox component information will be stored in a `.zcn` folder located in the home directory of the file system.

1. Make a new .zcn folder in the home Linux directory using

```
mkdir $HOME/.zcn
```
Note: For windows create a  folder named .zcn at `C:\Users\<windows_username>`path.

2. Copy the content from config.yaml to a new config.yaml file using

```
cp network/config.yaml $HOME/.zcn/config.yaml
```


3. To verify whether the config.yaml exists and network configuration is stored properly. Check the config.yaml details using the command

```
nano config.yaml
```


4. Open the `config.yaml` file located at `$HOME/.zcn` path of your system.

```
---
block_worker: https://demo.zus.network/dns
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

Zbox connects to the Züs network using the `block_worker` field. These network details are automatically fetched from the blockWorker's network API. Preferred Blobbers are also present which you can uncomment for using specified storage providers for handling your files.


### Starting Zbox

Start the Zbox by navigating back to the zboxcli directory using

```
cd zboxcli
```

and type
```
./zbox
```


On a successful run you will see a help section

