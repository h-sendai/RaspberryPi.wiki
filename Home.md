# Raspberry Piのメモ
 
## Raspbianをセットするときのメモ

以下Scientific LinuxをSLと書く。CentOSでもSLと同様のコマンドが使える。

### 用意するもの

* Raspberry Pi本体
* ACアダプタ
* マイクロSDカード
* マイクロSDカードにデータを書けるPC

デスクトップ環境でいろいろやりたい場合

* コネクタがHDMIなディスプレイ
* USBキーボード
* USBマウス

シリアルコンソールを使うとき

* TTL-232R-3V3 のような3.3Vで使えるUSBシリアル変換ケーブル
    * たとえば http://akizukidenshi.com/catalog/g/gM-05840/ で買えます

### SDイメージのダウンロード、書き込み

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

### 起動

配布イメージを書いたらRaspberry Piにつけて起動する。初回起動時には、自動でSDカード上の
ファイルシステムが拡張される。拡張終了後、自動でリブートする。

ユーザー名 pi、パスワード raspberryでログインする。ログイン後、passwdコマンドで
パスワードを変更する。

DHCPでIPアドレスをとれるような環境でLANケーブルを接続して起動すると
sshdが起動していてssh経由でアクセスできる。

キーボードの設定はデフォルトでUKキーボードになっている(ユーロ記号などが入力
できるようになっている)。日本語キーボード、US英語キーボードだとキーアサインが
違うので設定しなおす。設定しなおすにはraspi-configコマンドを起動してlocalisation
からキーボードの設定を選ぶ。

apt-getコマンドを使ってソフトウェアのアップデートを行う。

    % sudo apt-get update
    % sudo apt-get upgrade

