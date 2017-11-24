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

マスターサイト:　https://www.raspberrypi.org/downloads/raspbian/

国内ミラー:　http://ftp.jaist.ac.jp/pub/raspberrypi/raspbian/

デスクトップありイメージ: http://ftp.jaist.ac.jp/pub/raspberrypi/raspbian/images/

デスクトップなしイメージ: http://ftp.jaist.ac.jp/pub/raspberrypi/raspbian_lite/images/

日付が新しいzipファイルをダウンロードし展開して、SDカードにddコマンドで書く。
SDカードのデバイスファイルはSL 7ではlsblk -Sコマンドでわかる。

ddコマンドは

    (SL)  sudo dd bs=4M if=2017-07-05-raspbian-jessie.img of=/dev/sdX    conv=fsync
    (OSX) sudo dd bs=1m if=2017-07-05-raspbian-jessie.img of=/dev/rdiskX conv=sync

のようにconv=のオプションを付けておく。

### 起動

配布イメージを書いたらRaspberry Piにつけて起動する。初回起動時には、自動でSDカード上の
ファイルシステムが拡張される。拡張終了後、自動でリブートする。

sshdはデフォルトでは起動していないので、sshdを起動するにはモニター、キーボードを(デスクトップ
環境ありを選択した場合はマウスも)接続してログインするか、あるいはシリアルコンソールから
ログインし
	
    sudo systemctl enable ssh

する。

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

## 起動後のあれこれ

### デスクトップで起動するのをやめる、piユーザーの自動ログインをやめる

raspi-configコマンドの 3 Boot Options → B1 Desktop /CLIのうちから
適切なものを選択する。以下のものが選択可能である。

* B1 Console           Text console, requiring user login
* B2 Console Autologin Text console, automatically logged in as 'pi'
* B3 Desktop           Desktop GUI, requiring user login
* B4 Desktop Autologin Desktop GUI, automatically logged in as 'pi' user

### text consoleを選んだあとsplash screenを止める

raspi-configコマンドの 3 Boot Options → B1 Desktop /CLI →
B3 splash screen Choose graphical splash screen or text bootで
noを選択する。

あるいは/boot/cmdline.txtからsplash quietの2単語を取り除く。

