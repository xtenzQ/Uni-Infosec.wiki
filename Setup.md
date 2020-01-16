## Debugging, Flooding return address, Buffer overflow

- [Manjaro KDE 18.0 (x64)](https://manjaro.org/download/official/kde/) - I use this OS on my laptop
- GNU Debugger (I will provide `.gdbinit`)
- Base development kit

To install development kit on Manjaro, use:
```
sudo pacman -S base-devel
```
To install GNU debugger, type:
```
sudo pacman -S gdb
```
Clone `.gdbinit` from [xtenzQ/Gdbinit](https://github.com/xtenzQ/Gdbinit/):
```
git clone git://github.com/xtenzQ/Gdbinit/
```
And copy to `$HOME/.gdbinit`

## OpenSSL

Please, install OpenSSL on your virtual Linux OS. We use v1.0.1f to show how Heartbleed vulnerability works
- [OpenSSL v1.0.1f](https://ftp.openssl.org/source/old/1.0.1/openssl-1.0.1f.tar.gz)
