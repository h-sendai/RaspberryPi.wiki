# Overlay File Systemの利用

複数のRaspberry Pi (RPi)をネットワークブートさせることを考える。
配布されているRaspberry Pi OSの設定ファイルを書き換えなければ
ならないことがある。変更する設定ファイルには
各RPiで違う設定ファイルもあるが、共通する設定ファイルもある。
共通するものについてそれぞれで書き換えていては間違いが生じるし、
なにより面倒くさい。

## サーバー、ネットワーク環境

- サーバーはCentOS 8.2。
- ネットワークは192.168.10.0/24を使用。
- ネットワークブートするRPiは3台で、RPi 3 Model B (aabbccdd)、
RPi 3 Model B+ (eeffgghh)、RPi 4 Model B (iijjkkll)を使用。カッコ内は
シリアルナンバー。
- 使用ネットワークスイッチはCentreCOM 908TPL。

## サーバー側ディレクトリ構成

## 配布ディスクrawイメージからファイルを取り出す

http://ftp.jaist.ac.jp/pub/raspberrypi/raspios_lite_armhf/images/raspios_lite_armhf-2020-05-28/2020-05-27-raspios-buster-lite-armhf.zip をダウンロードし、unzipして
2020-05-27-raspios-buster-lite-armhf.imgを取り出す。
kpartx -a 2020-05-27-raspios-buster-lite-armhf.imgすると
/dev/mapper/loop0p1 (/boot)、/dev/mapper/loop0p2 (/)ができるので
それぞれ適当な場所にマウントする。

    # kpartx -a 2020-05-27-raspios-buster-lite-armhf.img
    # mount -o ro /dev/mapper/loop0p1 /mnt1
    # mount -o ro /dev/mapper/loop0p2 /mnt2

コピーするディレクトリを作りコピーする。コピーが終わったらumount、
kpartx -dする。

    # mkdir raspberry-pi-os
    # rsync -a /mnt2/ raspberry-pi-os/
    # rsync -a /mnt1/ raspberry-pi-os/boot
    # umount /mnt1
    # umount /mnt2
    # kpartx -d 2020-05-27-raspios-buster-lite-armhf.img

rsyncではなくcp -prでもよいかと思う。

## 方針

- 各RPiごとにNFS Rootを用意する。
- NFS RootにはRaspberry Pi OS全部を置くことにする。
- Raspberry Pi OS全体をコピーし、これを一番下のlowerdirにする。
- その上にlowerdirを作り、RPi共通設定はそこに置く。
- 各RPi用mergedディレクトリを作りそれをNFS exportする。

## overlay fsの構成

- lowerdirはsite-common:raspberry-pi-osとし、各RPi共通なものは
site-commonに書く(例: /etc/systemd/systemd-timesyncd.confのNTPサーバーの
指定。/etc/localtimeの向き先。場合によっては/etc/{passwd,group,shadow}。
- upperには各RPiで変更するファイルを書く(例: /etc/hostname)

## mountコマンド

ディレクトリ作成用シェルスクリプトを作った。githubリポジトリファイルの
ほうにおいたので
git clone https://github.com/h-sendai/RaspberryPi.git で取得できる。

- [ブートディレクトリ用 mount.boot](../blob/master/var/tftpboot/mount.boot)
- [ルートディレクトリ用 mount.nfsroot](../blob/master/var/tftpboot/mount.nfsroot)
- [ブートディレクトリ umount umount.boot](../blob/master/var/tftpboot/umount.boot)
- [ルートディレクトリ umount umount.nfsroot](../blob/master/var/tftpboot/umount.nfsroot)

## サーバー側/etc/exports

