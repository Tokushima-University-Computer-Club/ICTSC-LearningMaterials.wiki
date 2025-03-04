VRFとは
https://www.infraexpert.com/study/mpls5.html

大抵のサイトはip vrfコマンドでVRFの定義をしているが、IPv6が非対応になるという欠点があるため、現在ではvrf definitionを使用するのが推奨されている。  
（[Cisco IOS XE Everest 16.6.x（Catalyst 9300 スイッチ）IP マルチキャスト ルーティング コンフィギュレーション ガイド](https://www.cisco.com/c/ja_jp/td/docs/switches/lan/catalyst9300/software/release/16-6/configuration_guide/ip_mcast_rtng/b_166_ip_mcast_rtng_9300_cg/b_166_ip_mcast_rtng_9300_cg_chapter_011.html)
の「IPv6 VRF の設定」参照）

VRF利用の流れ
1. VRFを作成する。VRFで扱うアドレスファミリを設定する。
```
vrf definition vrf1
 !
 address-family ipv4
 exit-address-family
!
```

2. インターフェースをVRFに所属させる。**このとき、インターフェースに設定されているIPアドレスはすべて消去されるので通信断に注意！**
```
interface Tunnel0
 vrf forwarding vrf1
```

設定後、IPアドレスを設定する。

3. 必要に応じてVRFにルートを設定する。または、VRF上でルーティングプロトコルを動かす。
```
ip route vrf vrf1 0.0.0.0 0.0.0.0 Tunnel0

router ospf 2 vrf vrf1
 ...

router bgp 65000
 address-family ipv4 unicast vrf vrf1
 ...
```

VRfの一覧は、show vrfで確認できる。
```
C8K1#sh vrf
  Name                             Default RD            Protocols   Interfaces
  vrf1                             <not set>             ipv4,ipv6
```

VRF経路表の確認には、show ip routeの後にVRFを指定する。指定しない場合はいつもの「グローバルルーティングテーブル」が表示される。
```
show ip route vrf vrf1
```

VRFでBGPを動かす場合は、showコマンドでアドレスファミリがVPNv4,6に変わることに注意する。
BGPルートの確認には以下のコマンドを用いる。
```
show bgp vpnv4 unicast vrf vrf1 ...
```