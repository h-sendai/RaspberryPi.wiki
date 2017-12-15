Raspyberry Pi 3でネットワークブートするためのメモ

## 情報のありか

- Raspberry Pi財団のドキュメント: [NETWORK BOOT YOUR RASPBERRY PI](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bootmodes/net_tutorial.md)
- [Raspberry Pi 3でPXEネットワークブート](http://akkiesoft.hatenablog.jp/entry/20160806/1470411342)
- [Raspberry Piで簡単にネットワークブートができるようになったよ、という話](https://qiita.com/ysugi/items/ee88eed56e0234028228)

## 動作

- PXE、tftpでブートファイルシステムを取得
- ルートファイルシステムはNFSで取得

## 調べておくこと

Raspyberry Piのシリアル番号。わからなくてもOKだが複数の
Raspberry PiをネットワークブートするときにはNFSで供給される
ルートファイルシステムをわけておいたほうがよいかと思う。
(sshホストキーは各Raspberry Piで別のものにする必要が
あるから/etcの共有は難しいかもしれないので)。

/proc/cpuinfoのSerialの欄を
見ると書いてある。

    % grep Serial /proc/cpuinfo
    Serial      : 0000000012345678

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

