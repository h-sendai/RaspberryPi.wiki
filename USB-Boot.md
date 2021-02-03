# Raspberry Pi USB Mass Stroage Boot

USBメモリ、USBディスク、USB SSDなどUSB接続ストレージからブートする
方法をまとめておく。

## URL

各Raspberry PiでのUSB mass storageからのブート方法については以下のURLに
まとめられている:

https://www.raspberrypi.org/documentation/hardware/raspberrypi/bootmodes/msd.md

### RPi 4B

2020-09-03およびそれ以降のEEPROMブートローダを使うこと。``sudo vcgencmd bootloader_version``で確認できる。なっていない場合は
```
apt update
apt upgrade
apt full-upgrade
reboot
```

### RPi 3B+

すでにUSBブートできるようになっている。

### RPi 3B, 2B v1.2

One-time Programmable (OTP)メモリの書き換えが必要。
上のURLに書いてある。

## ストレージの用意

### SDカードをコピーする例

https://www.raspi.jp/2016/08/rpi3-and-pidrive-usbboot/ を見た。

SDカードからブート、USB機器を接続しファイルシステムを作成、
SDカードの中身をコピーする。SDカードにrsyncがはいっていなければ
いれておく。

```
parted /dev/sda
(parted) mktable msdos
(parted) mkpart primary fat32 0% 100M
(parted) mkpart primary ext4 100M 100%
(pqrted) quit

mkfs.vfat -n BOOT -F 32 /dev/sda1
mkfs.ext4 /dev/sda2

mount /dev/sda2 /mnt
mkdir /mnt/boot
mount /dev/sda1 /mnt/boot

rsync -ax / /boot /mnt

コピー後/mnt/etc/fstab、/mnt/cmdline.txtのPARTUUIDを
USBストレージのものに変更する。blkid /dev/sda1、
blkid /dev/sda2でPARTUUIDが取得できる。
```

### Rasbpberry Pi OSイメージファイルから起動

USBメモリに2021-01-11-raspios-buster-armhf-lite.imgを
```
pv 2021-01-11-raspios-buster-armhf-lite.img | dd of=/dev/sdg bs=1M iflag=fullblock oflag=direct conv=fsync
```
で書いて(pvコマンドはddの進捗状況がわかるようにするために使った)
SDカードをぬいたRaspberry Pi 3B+に接続しブートしてみた。
SDカード同様、最初のブートでディスク領域をメディアいっぱいに広げ、
自動でリブートした。

