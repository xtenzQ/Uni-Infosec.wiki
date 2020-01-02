First, install OpenSSL v1.0.1
```
$ cp ../../openssl-1.0.1f.tar.gz .
$ tar xvf openssl-1.0.1f.tar.gz
```
Configure it
```
$ mkdir openssl
$ cd openssl-1.0.1f
$ ./config no-dso --prefix=/yourdirtossl/openssl --
openssldir=/yourdirtossl/openssl
```
Compile it:
```
make
```
It will compile OpenSSL library code `libssl.a`, `libcrypto.a` in top directory `openssl-1.0.1f`