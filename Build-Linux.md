### How to install Go on Linux
    All build requirements here for 64-bit only.
#### Using wget
    wget https://dl.google.com/go/go1.13.linux-amd64.tar.gz
    tar -C /usr/local -xzf go1.13.linux-amd64.tar.gz
    rm go1.13.linux-amd64.tar.gz
Add Go to path (alternatively, add to .profile)
    export PATH=$PATH:/usr/local/go/bin
#### Using apt on Ubuntu18+ e.g. Ubuntu 18, Mint 19
    sudo apt update
    sudo apt install build-essentials
    sudo apt install git
#### Using yum on RHEL7+ e.g. Centos 7
    yum update -y
    yum install -y openssl-devel
    yum groupinstall -y "Development Tools"
    yum install -y git
    yum install -y wget
    yum install -y make
    yum install -y g++
### How to build zboxcli on Linux
    git clone https://github.com/0chain/zboxcli.git
    cd zboxcli
    make install

Make a .zcn folder and copy a sample yaml file that represents the dStorage network. Currently it is one.yaml/hero.yaml

    mkdir $HOME/.zcn
    cp network/one.yaml $HOME/.zcn/config.yaml

Type ./zbox and you should see the help list appear!