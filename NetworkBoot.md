Raspyberry Pi 3でネットワークブートするためのメモ

## 情報のありか

- Raspberry Pi財団のチュートリアル: [NETWORK BOOT YOUR RASPBERRY PI](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bootmodes/net_tutorial.md)
- [Raspberry Pi 3でPXEネットワークブート](http://akkiesoft.hatenablog.jp/entry/20160806/1470411342)
- [Raspberry Piで簡単にネットワークブートができるようになったよ、という話](https://qiita.com/ysugi/items/ee88eed56e0234028228)

上の最後にあげたページでは「SDカードにbootcode.binというファイルをおくだけで」と書かれているが
なぜかSDカードなしでもブートできました。書かれた当時と状況が変わっているのかもしれません。

## 動作

- PXE、tftpでブートファイルシステムを取得
- ルートファイルシステムはNFSで取得

## 調べておくこと

Raspyberry Piのシリアル番号。わからなくてもOKだが複数の
Raspberry PiをネットワークブートするときにはNFSで供給される
ルートファイルシステムをわけておいたほうがよいかと思う
(sshホストキーは各Raspberry Piで別のものにする必要が
あるが、これがルートファイルシステムにあるから)。

/proc/cpuinfoのSerialの欄を
見ると書いてある。

    % grep Serial /proc/cpuinfo
    Serial      : 0000000012345678

(下6桁はRaspberry Pi EthernetのMACアドレスベンダー部と同一
ようだ)。

## Raspberry Pi 3の準備

USBブートモードを有効にする(Raspberry PiのEthernetはUSB接続に
なっている)。

普通にSDカードから起動できるようにしておく。
/boot/config.txtの最後に

    program_usb_boot_mode=1

を追加。再起動後

    % sudo vcgencmd otp_dump | grep 17:
    17:3020000a

となればよい。一度やればOKなのでconfig.txtに追加した行は削除しておく。
この状態でSDカードがささっていれば普通にSDカードからブートする。

Raspberry Pi側の準備はこれで終了。停止させてSDカードを抜いておく。

## PXEサーバー、tftpサーバー、NFSサーバーの準備

dnsmasqでPXE、tftpサーバーを構築する。dnsmasqはDNS, DHCP, TFTP
を提供する。

Scinentific Linux 7, CentOS 7ではlibvirtdが動いていると自動的に
dnsmasqが起動している。libvirtd用とは違う設定で動かす(かもしれない)
ので今回は [Arch Liniux](http://www.archlinux.org/) をサーバーとした。

    pacman -S dnsmasq

設定ファイルは/etc/dnsmasq.conf。下のように書く:

    port=0
    bogus-priv
    interface=enp2s0
    dhcp-range=192.168.10.50,192.168.10.150,255.255.255.0,12h
    pxe-service=0,"Raspberry Pi Boot"
    enable-tftp
    tftp-root=/var/tftpboot
    log-dhcp

- port=0でDNS機能を停止。
- bogus-privでプライベートIPアドレスの逆引きにはno such domainと応答
(今回はDNS機能を停止しているのであまり関係ない)。
- NICが2枚ついているPCを使い、片方が組織内LANに接続していたのでinterface=enp2s0
でdnsmasqが応答するNICをプライベートネットワークに限定するために指定。
- dhcp-rangeは [チュートリアル](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bootmodes/net_tutorial.md)
では最後にproxyを付けているが、これを付けていると他にDHCPサーバーが必要
なようなのではずした。12hは有効期限12時間。
- enable-tftpでtftpを動作させる。
- tftp-rootでtftpのルートディレクトリを指定。
- log-dhcpでdhcpのログをとる。ログはsudo journalctlで読める。

dnsmasqを起動:

    systemctl start dnsmasq
    リブート後に自動起動するには
    systemctl enable dnsmasq

TFTPサーバー用コンテンツ。/var/tftpboot/12345678 (12345678はRaspberry Piの
シリアル番号)とディレクトリを作って/boot以下のファイルをコピー。ただし
bootcode.binはTFTPサーバールートディレクトリ直下に置く:

    /var/tftpboot/bootcode.bin
                 /12345678/COPYING.linux
                          /LICENCE.broadcom
                          /LICENSE.oracle
                          /bcm2708-rpi-0-w.dtb
                          :
                          /cmdline.txt
                          /overrays/README
                                   /adau1977-adc.dtbo
                                   :
                          /start.elf
                          :
                          /vmlinuz

NFSサーバーの設定。サーバーのインストール:

    pacman -S nfs-utils

設定ファイルは/etc/exports:

    /home/nfs 192.168.10.0/24(rw,no_root_squash)

nfsサーバーの起動は

    systemctl start nfs-server
    (自動起動するなら)
    systemctl enable nfs-server

/home/nfsの下にRaspberry Piのシリアル番号のディレクトリを作って
Raspberry Piのルートパーティションを展開。SDカードからコピーするか
イメージファイルをマウントしてコピーするかする。イメージファイルは
kpartxを使うとマウント可能になる:

    kpartx -a /home/username/2017-11-29-raspbian-stretch-lite.img
    mount /dev/mapper/loop0p2 /mnt
    /mntにイメージファイルのルートパーティションが現れる
    コピーし終わったら
    umount /mnt
    kpartx -d /home/username/2017-11-29-raspbian-stretch-lite.img

/var/tftpboot/12345678/cmdline.txtの編集:

    dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/nfs nfsroot=192.168.10.204:/home/nfs/12345678,vers=3 rw ip=dhcp rootwait elevator=deadline

nfsroot=でvers=3を指定しておかないとNFSマウントできない。
console=serial0,115200でシリアルコンソールにもメッセージがでるようにしておくと
端末エミュレータのスクロールバックで起動メッセージを全部読めるので便利。

これでRaspberry Piの電源をいれると起動する。起動しない場合はサーバー側で
tcpdumpするなりしてパケットがきているかどうか見るなどする。

起動時にresize2fs_once.serviceでエラーがでる(SDカードに書いて起動すると
最初の起動でSDカードいっぱいにパーティションを拡張するサービス)が

    systemctl disable resize2fs_once.service

で出なくなる。


