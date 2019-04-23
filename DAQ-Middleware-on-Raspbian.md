# DAQ-Middlewareのセットアップ

RaspbianでDAQ-Middlewareをセットアップする方法について書いておきます。
Raspbian LiteでGUI無しでRaspbianをセットアップしたところからの話です。

# パッケージのインストール

以下のパッケージをインストールしておきます。環境の準備具合によっては
すでに入っている場合もあります(すでにインストールされている状態で
apt-get installしても問題は生じません)。

    apt-get install rpm2cpio
    apt-get install build-essential
    apt-get install omniorb
    apt-get install libomniorb4-dev
    apt-get install omniidl
    apt-get install omniorb-nameserver
    apt-get install libxerces-c-dev
    apt-get install libxalan-c-dev
    apt-get install libtool-bin
    apt-get install uuid-dev
    apt-get install autogen
    apt-get install autoconf
    apt-get install libboost-all-dev
    apt-get install bc
    apt-get install libxml2-utils
    apt-get install libxml2-dev
    apt-get install xinetd

インストール終了後、

    systemctl stop omniorb-nameserver
    systemctl disable omniorb-nameserver

としてomniorb nameserverの自動起動を停止させておきます(停止させておかないと
run.pyでDAQシステムの起動に失敗します)。

# OpenRTM-aistのインストール

[OpenRTM-aistのSRPM](http://daqmw.kek.jp/rpm/el7/SRPMS/OpenRTM-aist-1.0.0-8.r1971.el7.src.rpm)
を取得し、rpm2cpioでファイルを取り出します。

