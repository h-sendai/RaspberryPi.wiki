# Raspberry Piのメモ
 
## Raspbianをセットするときのメモ

以下Scientific LinuxをSLと書く。CentOSでもSLと同様のコマンドが使える。

### SDイメージのダウンロード

RaspbianあるいはRaspbian Liteのイメージをダウンロードする。

マスターサイトは https://www.raspberrypi.org/downloads/raspbian/ にある。
国内ミラーは Desktop 付きなら http://ftp.jaist.ac.jp/pub/raspberrypi/raspbian/images/ ,
Desktopが不要なら http://ftp.jaist.ac.jp/pub/raspberrypi/raspbian_lite/images/ から
日付が新しいものをダウンロードして、展開して、SDカードにddコマンドで書く。
SDカードのデバイスファイルはSL 7ではlsblk -Sコマンドでわかる。

ddコマンドは

    (SL)  sudo dd bs=4M if=2017-07-05-raspbian-jessie.img of=/dev/sdX    conv=fsync
    (OSX) sudo dd bs=1m if=2017-07-05-raspbian-jessie.img of=/dev/rdiskX conv=sync

のようにconv=のオプションを付けておく。
