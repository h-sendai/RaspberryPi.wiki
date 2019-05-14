# ISC DHCPD、その他を使ってネットワークブート

[[NetworkBoot|NetworkBoot]] ではdnsmasqのdhcp, tftpの機能を使ったが、ISC DHCPD、
tftp-serverパッケージのtftpdを使ってネットワークブートすることも
可能である。すでにdhcpdとしてISC dhcpdを使っているところでは
設定を共通化できるので便利かもしれない。

参考ページ

[HOWTO: configuring network booting using isc-dhcp-server options](https://www.raspberrypi.org/forums/viewtopic.php?t=209247)

# 利用Raspberry Pi

今回はRaspberry Pi 3 type B +を使った。SDカードをぬいておけば
自動でネットワークブートを試みるようになっていた。

以下ではこのRaspiのシリアル番号が12345678とする。
シリアル番号は

    grep Serial /proc/cpuinfo

でわかる。

# /etc/dhcp/dhcpd.confの設定

diskless00はPCのdiskless client、hsrp05-exp0がRaspberry Pi 3+。

    default-lease-time 180;
    max-lease-time 180;
    subnet 192.168.10.0 netmask 255.255.255.0 {
            range 192.168.10.120 192.168.10.130;
    }
    
    allow booting;
    allow bootp;
    class "pxeclients" {
       match if substring(option vendor-class-identifier, 0, 9) = "PXEClient";
       next-server 192.168.10.204;
    #  filename "pxelinux.0";
    }
    
    host diskless00 {
        hardware ethernet 00:01:03:04:05:06;
        fixed-address 192.168.10.110;
        option host-name "diskless00";
        filename "pxelinux.0";
    }
    
    # Raspberry Pi
    host hsrp05-exp0 {
        hardware ethernet b8:27:eb:01:02:03;
        fixed-address 192.168.10.209;
        option host-name "hsrp05-exp0";
        option tftp-server-name "192.168.10.204";
        next-server 192.168.10.204;
        filename "bootcode.bin";
    }

option tftp-server-name "192.168.10.204"; が必要なようだ。

# /var/lib/tftpboot へファイルを配置

tftp-serverのtftpdを使ったので/var/lib/tftpboot/ 以下がtftpdのrootディレクトリ
になる。
ここにSDカードから/bootのファイル群をとりだしていれる。
bootcode.binだけはtftpboot直下におく。
その他はシリアル番号と同じ名前のディレクトリを作り、その下に配置する。

    /var/lib/tftpboot/bootcode.bin
                     /123456/COPYING.linux
                            /LICENCE.broadcom
                            /LICENSE.oracle
                            /bcm2708-rpi-0-w.dtb
                               :
                            /kernel.img
                            /kernel7.img
                            /start.elf
                            /start_cd.elf			    
                               :

# NFS root

NFSは、dnsmasqを使う場合と同じ。

    # /etc/exports
    /home/raspi-root 192.168.10.0/24(rw,no_root_squash)

/home/raspi-root/12345678/ ディレクトリを作り、そこにSDカードから
ルートパーティションのファイル群をコピーする。

# /etc/fstabの修正

SDカードからファイル群をとってきたときには/etc/fstabからSDカードの
行を消す(あるいはコメントアウト)しておく。

# Raspberry Pi 3 Type Bがブートできない

RPi 3 Type B+ (プラスがあるもの)は上記設定でネットワークブートできたのだが
プラスがつかないRPi 3 Type Bは上記設定ではブートできない。

上の参考ページに

    option vendor-encapsulated-options "Raspberry Pi Boot";

というのがあるのでやってみたが、

    option vendor-encapsulated-options "Raspberry Pi Boot   "
    (3個余計にスペースがある)
    option vendor-encapsulated-options 6:1:3:a:4:0:50:58:45:9:14:0:0:11:52:61:73:70:62:65:72:72:79:20:50:69:20:42:6f:6f:74:ff;

も試してみたが動かない。

tcpdumpで見るとサーバーのdhcpがreplyしたあとtftpでファイルをとりにきていない。

    IP 0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request [|bootp]
    IP 192.168.10.204.67 > 192.168.10.206.68: BOOTP/DHCP, Reply, length 300
    (これ以降RPiからパケットがでてこない)

RPi 3 Type Bのfirmwareは、

    # vcgencmd version
    Feb 12 2019 19:42:42
    Copyright (c) 2012 Broadcom
    version 8eff5e4023657a8b3b59e1f90dc966f62d74908c (clean) (release) (start)

だったのをSDカードからブートし、apt-get update; apt-get upgradeで

    # vcgencmd version
    Mar 27 2019 15:45:53
    Copyright (c) 2012 Broadcom
    version 2e98b31d18547962e564bdf88e57b3df7085c29b (clean) (release) (start)

になった。これはネットワークブートできたRPi 3 Type B+と同じバージョンだ。

上のページ: [HOWTO: configuring network booting using isc-dhcp-server options](https://www.raspberrypi.org/forums/viewtopic.php?t=209247)
にあるdhcpd.confでやってみるとブートした。が、ちょっと変更して

    host hsrp03-exp0 {    # Pi3B
        hardware ethernet b8:27:eb:5a:5a:bf;
        fixed-address 192.168.10.207; # これを追加
        option host-name "hsrp03-exp0";
    }

fixed-addressを追加すると

    IP 0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request [|bootp]
    IP 192.168.10.204.67 > 192.168.10.206.68: BOOTP/DHCP, Reply, length 300

で止まってしまってtftpでファイルをとりにこない。
tcpdumpで、fixed-addressを付けるときと付けないときとで送られるdhcp option
を見ても違いはない。
fixed-addressを付けないときはDHCP OFFERのまえにサーバーから192.168.10.206に
pingが送られている。
ということで、ためしに上のBOOTP/DHCP replyで止まっているところでpingを送って
みたらtftpでファイル取得を始め、ネットワークブートができるようになった。

dhcpd.confの設定をType B+と同様に戻して、BOOTP/DHCP replyのところで止まっている
状態で、同じネットワークスイッチにつながっているマシンであらぬ方向にpingを
流したらtftpでファイル取得を開始するようになった。

ということで、dhcpd.confの設定はType B+と同様でよく、BOOTP/DHCP replyが
届いていないか、ほかのへんな状態になっているのではないか?

使用していたスイッチはCentreCOMのGS908TPLだがBuffaloのものに変えたら
サーバー側にBOOTP/DHCP Requestすら到達しなくなってしまった。
