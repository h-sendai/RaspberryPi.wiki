# RaspbianをIntel CPU上で動かす方法

qemuを使ってIntel CPU上でRaspbianを動かす方法。

## 参考にしたページ

- https://qiita.com/Nebutan/items/1cffada81e61a9f2ed58

Raspbianを新しくしたのとホスト側がCentOS 7以外はここに
書かれている方法で起動できる。

## CentOS 7での準備

CentOS 8用qemu RPMパッケージがなかったのでCentOS 7で
テスト。CentOS 7ならEPELにqemu-system-armパッケージがある。

    centos7# yum install epel-release
    centos7# yum --enablerepo=epel install qemu-system-arm

## Raspbianとqemu用カーネル、Device Treeの用意

http://ftp.jaist.ac.jp/pub/raspberrypi/raspbian_lite/images/ から
zipファイルをダウンロード。zipを展開。

    centos7% mkdir raspbian
    centos7% cd raspbian
    centos7% cp /どこか/2020-02-13-raspbian-buster-lite.img .
    centos7% cd ..
    centos7% git clone https://github.com/dhruvvyas90/qemu-rpi-kernel


コマンド行が長くなるのでrunというシェルスクリプトを
作る。

    #!/bin/sh
    
    qemu-system-arm \
    -kernel qemu-rpi-kernel/kernel-qemu-4.19.50-buster \
    -cpu arm1176 \
    -M versatilepb \
    -dtb qemu-rpi-kernel/versatile-pb.dtb \
    -m 256 \
    -no-reboot \
    -serial stdio \
    -append 'root=/dev/sda2 panic=1' \
    -hda raspbian/2020-02-13-raspbian-buster-lite.img \
    -net nic -net user,hostfwd=tcp::5022-:22

これで次のようなディレクトリ構造になる。

    |-- qemu-rpi-kernel
    |   |-- README.md
    |   |-- kernel-qemu-3.10.25-wheezy
    |   |-- kernel-qemu-4.14.79-stretch
    |   |-- kernel-qemu-4.19.50-buster
    |   |-- kernel-qemu-4.4.34-jessie
    |   |-- tools
    |   |   |-- README.md
    |   |   |-- build-kernel-qemu
    |   |   |-- build-kernel-qemu.conf-4.14.79
    |   |   |-- config_file
    |   |   |-- config_file_3.10.25
    |   |   |-- config_file_4.19.50
    |   |   |-- config_file_4.4.34
    |   |   |-- config_ip_tables
    |   |   |-- config_loopdev
    |   |   |-- config_webcam
    |   |   |-- linux-arm-4.4.34.patch
    |   |   |-- linux-arm.patch
    |   |   `-- qemu_choose_vm.sh
    |   `-- versatile-pb.dtb
    |-- raspbian
    |   `-- 2020-02-13-raspbian-buster-lite.img
    `-- run

./runで走らせるとrunを走らせた端末にRaspbianの出力がでる。
ログインプロンプトがでたらユーザー名、パスワードを入力する。
ログイン後、

    systemctl start ssh

でsshdを起動するとホスト側からssh -p 5022 127.0.0.1でアクセス
可能になる。

qemu built-in DHCPによりIPアドレスが取得でき、qemuの
IPマスカレードによりホスト側ネットワークを経由して外の
サイトとアクセスができる。ただしTCP, UDPのみが実装されており、
ICMPは実装されていないのでpingは使えない。
(参考)
https://wiki.archlinux.org/index.php/QEMU#User-mode_networking

## ToDo

- Raspbian入出力がでている端末でC-cを叩くとqemu自体が終了する(Raspbian側に
C-cが伝わらない)。

