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

## 配布ディスクrawイメージからファイルを取り出す

## overlay fsの構成

- lowerdirはsite-common:raspberry-pi-osとし、各RPi共通なものは
site-commonに書く(例: /etc/systemd/systemd-timesyncd.confのNTPサーバーの
指定。/etc/localtimeの向き先。場合によっては/etc/{passwd,group,shadow}。

- upperには各RPiで変更するファイルを書く(例: /etc/hostname)

## mountコマンド

## サーバー側/etc/exports

