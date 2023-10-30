
### How to build on Windows

Windows 64bit (tested with Windows 11)

1. Installing msys2 from [here](https://github.com/msys2/msys2-installer/releases/download/2023-05-26/msys2-x86_64-20230526.exe).
2. Open MSYS2 MINGW64 shell. The MINGW64 shell window should look similar to the screenshot below.

![mingw64 shell](https://github.com/0chain/zboxcli/assets/65766301/b0a1d1cb-a08b-44df-8f80-960972f85fdb)


3. Install the following libraries:
```
pacman -S base-devel git gcc make
```
4. Install clang, go for mingw64 and unzip
```
pacman -S  mingw-w64-x86_64-clang mingw-w64-x86_64-go unzip
```
5. Set environment variables
```
export GOROOT=/mingw64/lib/go
export GOPATH=/mingw64
export PATH=$PATH:$GOROOT/bin

# use clang as a default compiler for CGO
go env -w "CC=/mingw64/bin/clang.exe"
```

5. Clone zboxcli
```
git clone https://github.com/0chain/zboxcli.git
```
6. Navigate to zboxcli and run the following command:
```
cd zboxcli
make install
```
7. Download necessary dll files as zip from [here](https://github.com/0chain/zboxcli/files/11840033/windows.dll.s.zip). Unzip and copy dll's to the following path C:\msys64\home\<your_windows_username>\zboxcli (This directory is created when MSYS2  is installed and zboxcli is cloned under MSYS2 MINGW64 shell).

```
wget https://github.com/0chain/zboxcli/files/11840033/windows.dll.s.zip
unzip windows.dll.s.zip
```

8. Now rename `zbox` file under zboxcli directory(C:\msys64\home\<your_windows_username>\zboxcli) to `zbox.exe`. See the screenshot below for reference: 

![zbox file rename](https://github.com/0chain/zboxcli/assets/65766301/ad56d40d-6401-4c74-a80a-563220d5773c)


9. Launch Windows PowerShell and navigate to the zboxcli directory (typically located at C:\msys64\home<your_windows_username>\zboxcli). Execute the `./zbox` command to display the comprehensive help list. Refer to the screenshot below for help:

![powershell](https://github.com/0chain/zboxcli/assets/65766301/f48ac6b4-4f53-4046-8c5f-ce19c47537f9)
