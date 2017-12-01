# 準備

armhf用バイナリを生成するコンパイラをセットする：

    sudo apt-get install gcc-arm-linux-gnueabihf

これでstdioなどを使う単純なプログラムはarm-linux-gnueabihf-gccを使えば作れるようになる。

## 例題
    # makefile
    CC = arm-linux-gnueabihf-gcc
    PROG = sample
    CFLAGS += -g -O2 -Wall
   
    all: $(PROG)

sample.c:

    #include <stdio.h>

    int main(int argc, char *argv[])
    {
        printf("hello, world\n");
    
        return 0;
    }

でmakeしたプログラムsampleをraspberry piにコピーして実行するとちゃんと表示される。lddでみると

    % ldd sample
    linux-vdso.so.1 (0x7ee92000)
    /usr/lib/arm-linux-gnueabihf/libarmmem.so (0x76f19000)
    libc.so.6 => /lib/arm-linux-gnueabihf/libc.so.6 (0x76dc6000)
    /lib/ld-linux-armhf.so.3 (0x76f41000)

## Mutiarchのセット
各種ライブラリのセットを便利にするために、
https://wiki.debian.org/Multiarch/HOWTO に従ってMultiarchの設定をする。Raspbianはarmhf (hf: hard float)。

    sudo dpkg --add-architecture armhf
    sudo apt-get update

## 例題: less を configure; makeする

libtinfoライブラリが必要なのでapt-get install libtinfo-dev:armhfでセットする:

    debian% sudo apt-get install libtinfo-dev:armhf
    Building dependency tree       
    Reading state information... Done
    The following additional packages will be installed:
      gcc-6-base:armhf libc6:armhf libgcc1:armhf libtinfo5:armhf
    Suggested packages:
      glibc-doc:armhf locales:armhf
    The following NEW packages will be installed:
      gcc-6-base:armhf libc6:armhf libgcc1:armhf libtinfo-dev:armhf
      libtinfo5:armhf
    0 upgraded, 5 newly installed, 0 to remove and 0 not upgraded.
    Need to get 2,915 kB of archives.
    After this operation, 9,603 kB of additional disk space will be used.
    Do you want to continue? [Y/n] 
    (以下略)

configure時にCCでコンパイラを指定、--host=arm-linux-gnueabihfでクロスコンパイルであることを指定する:

    tar xf less-487.tar.gz
    cd less-487
    CC=arm-linux-gnueabihf-gcc ./configure --host=arm-linux-gnueabihf
    make


