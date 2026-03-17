---
title: 'VMwareでSSHするためにIPアドレスではなくローカルドメインを利用する'
description: 'VMwareでSSHするためにIPアドレスではなくローカルドメインを利用する'
pubDate: '2026/3/18'
tags: ['Linux', 'Ubuntu', 'VMWare', 'ローカル開発環境']
---

## これは

VMWareの仮想マシンにSSHする際、毎回IPアドレスをチェックしてからSSHしなくてはいけなくなるのでめんどくさい。
またIPはローカルネットワークでDHCPで割り振る設定にしてるし、DHCPの範囲外のIPを設定する、とかもめんどくさい。
なので、ローカルドメインで解決できないか検討した内容

## avahi daemonを使う

avahi daemonを使えばローカルドメインを使えるらしい。そして大きな設定は不要そう。
なので、これを使う。

以下の内容で時間やIPアドレス、Hostname、ユーザ名はマスクしている

### インストール

`avahi-daemon`をインストールする
```console
# apt install avahi-daemon
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libavahi-common-data libavahi-common3 libavahi-core7 libdaemon0 libnss-mdns
Suggested packages:
  avahi-autoipd avahi-autoipd | zeroconf
The following NEW packages will be installed:
  avahi-daemon libavahi-common-data libavahi-common3 libavahi-core7 libdaemon0 libnss-mdns
0 upgraded, 6 newly installed, 0 to remove and 0 not upgraded.
Need to get 242 kB of archives.
After this operation, 1382 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
```

### 稼働確認

インストールできたので、起動できてるかどうか確認する
```console
# systemctl status avahi-daemon
● avahi-daemon.service - Avahi mDNS/DNS-SD Stack
     Loaded: loaded (/usr/lib/systemd/system/avahi-daemon.service; enabled; preset: enabled)
     Active: active (running) since [TIME]; 3min 14s ago
TriggeredBy: ● avahi-daemon.socket
   Main PID: 1824 (avahi-daemon)
     Status: "avahi-daemon 0.8 starting up."
      Tasks: 2 (limit: 4546)
     Memory: 824.0K (peak: 1.0M)
        CPU: 65ms
     CGroup: /system.slice/avahi-daemon.service
             ├─1824 "avahi-daemon: running [[HOSTNAME].local]"
             └─1825 "avahi-daemon: chroot helper"

[TIME] [HOSTNAME] avahi-daemon[1824]: Joining mDNS multicast group on interface lo.IPv6 with address ::1.
[TIME] [HOSTNAME] avahi-daemon[1824]: New relevant interface lo.IPv6 for mDNS.
[TIME] [HOSTNAME] avahi-daemon[1824]: Joining mDNS multicast group on interface lo.IPv4 with address 127.0.0.1.
[TIME] [HOSTNAME] avahi-daemon[1824]: New relevant interface lo.IPv4 for mDNS.
[TIME] [HOSTNAME] avahi-daemon[1824]: Network interface enumeration completed.
[TIME] [HOSTNAME] avahi-daemon[1824]: Registering new address record for [IPV6] on enp2s0.*.
[TIME] [HOSTNAME] avahi-daemon[1824]: Registering new address record for [IPV4] on enp2s0.IPv4.
[TIME] [HOSTNAME] avahi-daemon[1824]: Registering new address record for ::1 on lo.*.
[TIME] [HOSTNAME] avahi-daemon[1824]: Registering new address record for 127.0.0.1 on lo.IPv4.
[TIME] [HOSTNAME] avahi-daemon[1824]: Server startup complete. Host name is [HOSTNAME].local. Local service cookie is 1117704373.
```

自動起動もされてるログも出てそう[^1]だが念の為確認すると、ちゃんと登録されてそう
```console
# systemctl list-unit-files | grep avahi
avahi-daemon.service                         enabled         enabled
avahi-daemon.socket                          enabled         enabled
```

稼働確認したログの最後に`[HOSTNAME].local`というHostnameが確認できるので、これでアクセスできるか試せば良さそう。

### 接続してみる

できたできた
```console
$ ssh [USERNAME]@[HOSTNAME].local
The authenticity of host '[HOSTNAME].local ([IPV6])' can't be established.
ED25519 key fingerprint is: SHA256:[FINGERPRINT]
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:9: [IPV4]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '[HOSTNAME].local' (ED25519) to the list of known hosts.
[USERNAME]@[HOSTNAME].local's password: 
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.8.0-106-generic aarch64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

This system has been minimized by removing packages and content that are
not required on a system that users do not log into.

To restore this content, you can run the 'unminimize' command.
Last login: [TIME] from [IPV4]
[USERNAME]@[HOSTNAME]:~$ 
```

## まとめ

最近ラズパイも使いたいと思っていたので、これを応用できそう。

[^1]: ここ
	avahi-daemon.service - Avahi mDNS/DNS-SD Stack
		Loaded: loaded (/usr/lib/systemd/system/avahi-daemon.service; enabled; preset: enabled)
		Active: active (running) since [TIME]; 3min 14s ago
