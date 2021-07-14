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

This might take a couple of minutes. Sample output after completion of make command

![img](https://gblobscdn.gitbook.com/assets%2F-MWVCk1eOhyqygYbBmaW%2F-MYCmSw9Rdkgr7kTQgkv%2F-MYCnPdUoz8HEal_FVIK%2Fzboxmake%20install.JPG?alt=media&token=861f7eba-40e8-4dfa-b9d5-bd8ee5434e77)‌

4. Now connect the Zbox to the 0Chain network. Configuration for the 0chain network by default is stored in`network/one.yaml`file which we will copy to a new`config.yaml`file. The config.yaml file and all the other Zbox component information will be stored in a new `zcn` folder located in the home directory of the file system

5. Make a new .zcn folder in the home Linux directory using

```
mkdir $HOME/.zcn
```

`.` is used to denote a hidden folder in Linux

6. Copy the content from one.yaml to a new config.yaml file using

```
cp network/one.yaml $HOME/.zcn/config.yaml
```

To verify whether the config.yaml exists and network configuration is stored properly. From the Linux home directory navigate to `.zcn` folder and use `ls`command . You will see config.yaml listed.-

![img](https://gblobscdn.gitbook.com/assets%2F-MWVCk1eOhyqygYbBmaW%2F-MYCmSw9Rdkgr7kTQgkv%2F-MYComW_83F6kXZ8WTCk%2Fzboxzcn2.JPG?alt=media&token=a2f8868e-09d4-477f-a1a4-cb5770304fad)‌

7. Check the config.yaml details using

```
nano config.yaml
```

![img](https://gblobscdn.gitbook.com/assets%2F-MWVCk1eOhyqygYbBmaW%2F-MYCmSw9Rdkgr7kTQgkv%2F-MYCpZLY1wT2Fl2HxhzV%2Fzcnconfig.JPG?alt=media&token=2ab50ec5-7da5-44ae-a3cd-4e264cbea93b)

Zbox will connect to the 0Chain network mentioned in the block worker field. These network details are automatically fetched from the blockWorker's network API. Preferred Blobbers are also present which you can uncomment for using specified storage providers for handling your files. 

‌