# 準備

armhf用バイナリを生成するコンパイラをセットする：

    sudo apt-get install gcc-arm-linux-gnueabihf

これでstdioなどを使う単純なプログラムはarm-linux-gnueabihf-gccを使えば作れるようになる。

各種ライブラリのセットを便利にするために、
https://wiki.debian.org/Multiarch/HOWTO に従ってMultiArchの設定をする。Raspbianはarmhf (hf: hard float)。

    sudo dpkg --add-architecture armhf
    sudo apt-get update
