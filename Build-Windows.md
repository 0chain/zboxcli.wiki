
### How to build on Windows

Windows 64bit (tested with Windows 11)

1. Download the latest windows zboxcli archive `zbox-windows.zip` release from [here](https://github.com/0chain/zboxcli/releases/latest).

2. Extract the executable `zbox.exe` from `zbox-windows.zip`.

3. Make a .zcn folder and copy [config.yaml](https://github.com/0chain/zboxcli/blob/staging/network/config.yaml) file that represents the dStorage network.

```
mkdir $HOME/.zcn
cp network/config.yaml $HOME/.zcn/config.yaml
```
4. Now run the executable `zbox.exe` in Windows Command Prompt and you should see the help list appear!
