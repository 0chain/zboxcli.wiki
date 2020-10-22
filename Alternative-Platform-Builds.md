# Alternative Platform Builds

The following platform requires building the MCL/BLS libraries with build flag MCL_USE_GMP=0

The supplied script does it all for you. It may also be used as basis for adaption for other platforms. 

## ARM64 Linux (Raspberry PI 3B or greater) Ubuntu 18+ (APT based package manager)
### Tested on ARM64 Ubuntu 20.04 Mate (64-Bit) Beta
### Tested on Raspberry PI OS (64-Bit) Beta   

Download [pibuild.sh](https://raw.githubusercontent.com/0chain/zboxcli/master/pibuild.sh)

`wget https://raw.githubusercontent.com/0chain/zboxcli/master/pibuild.sh`

Run script with:-

`bash pibuild.sh`