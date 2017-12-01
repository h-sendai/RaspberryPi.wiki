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

各種ライブラリのセットを便利にするために、
https://wiki.debian.org/Multiarch/HOWTO に従ってMultiArchの設定をする。Raspbianはarmhf (hf: hard float)。

    sudo dpkg --add-architecture armhf
    sudo apt-get update
