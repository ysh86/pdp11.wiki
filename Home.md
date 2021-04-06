Welcome to the pdp11 wiki!

Performance
============================================

build V6 kernel:
--------------------------------------
```bash
$ time ~/tmp/pdp11/build/pdp11 ~/tmp/UNIX_V6 /bin/sh run > /dev/null

real 0m3.920s
user 0m3.463s
sys  0m0.335s
```

TODO
============================================
* ls: readdir() で getc() している...
* chroot: 甘いな
    * root が相対パスだと chdir した時にずれてしまう
    * openat とか使えないか？


misc
============================================

gcc 9.2.0 pdp11
--------------------------------------
```bash
# --prefix=${HOME}/tmp/pdp11/gcc --target=pdp11-aout
# --enable-languages=c
$ make all-gcc
$ make install-gcc
```
