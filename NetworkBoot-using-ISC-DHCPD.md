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
