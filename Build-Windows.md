
### How to build on Windows

Windows 64bit (tested with Windows 11)

1. Installing msys2 from [here](https://github.com/msys2/msys2-installer/releases/download/2023-05-26/msys2-x86_64-20230526.exe).
2. Open MSYS2 MINGW64 shell.
3. Install the following libraries:
```
pacman -S base-devel git gcc make
```
4. Install clang 
```
pacman -S  mingw-w64-x86_64-clang
```
5. Install go for mingw64 
```
pacman -S mingw-w64-x86_64-go
```
Note : Restart mingw64 shell for Go to make changes.

6. Clone zboxcli
```
git clone https://github.com/0chain/zboxcli.git
```
7. Navigate to zboxcli and run the following command :
```
make install
```
8. Download necessary dll files as zip from [here](https://github.com/0chain/zboxcli/files/11840033/windows.dll.s.zip). 

9. Unzip and copy dll's to zboxcli directory. The zboxcli directory will be available at the following path `
C:\msys64\home\<windows_username>\zboxcli` if cloned under mingw64 shell.

10. Now run the `./zbox` command under zboxcli directory and the help list will appear.






