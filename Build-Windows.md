
### How to build on Windows

Windows 64bit (tested with Windows 11)

1. Installing msys2 from [here](https://github.com/msys2/msys2-installer/releases/download/2023-05-26/msys2-x86_64-20230526.exe).
2. Open MSYS2 MINGW64 shell.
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
6. Navigate to zboxcli and run the following command :
```
make install
```
7. Download necessary dll files as zip from [here](https://github.com/0chain/zboxcli/files/11840033/windows.dll.s.zip).
```
wget https://github.com/0chain/zboxcli/files/11840033/windows.dll.s.zip
unzip windows.dll.s.zip
```

8.  Now run the `./zbox` command under zboxcli directory and the help list will appear.
