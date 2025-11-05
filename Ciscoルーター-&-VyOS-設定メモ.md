## **Ciscoルーター設定**

プロンプト

\>: User Exec Mode 

#: Privileged Exec Mode: 特権EXECモード

(config)#: Global Configuration Mode: 設定モード

### **基本操作**

- **特権モードに移行**
    
    ```plaintext
    > enable
    # 
    ```
    
- 現在の設定表示
    
    ```plaintext
    # show running-config
    
    (省略して)
    # sh run
    ```
    
    - interface階層だけ見る場合はこの後にinterface <interface>と続ける
    - その他の階層だけ見る場合は後に” | sec (階層…)”と続ける

- ARPテーブルを確認する
    
    ```cisco
    Router>show ip arp

    Protocol  Address          Age (min)  Hardware Addr   Type   Interface
    Internet  192.168.20.1            7   5000.0001.0000  ARPA   GigabitEthernet1
    Internet  192.168.20.2            -   5000.0002.0000  ARPA   GigabitEthernet1
    Internet  192.168.40.1            -   5000.0002.0001  ARPA   GigabitEthernet2
    Internet  192.168.40.17           8   0050.7966.6805  ARPA   GigabitEthernet2
    ```

- ルーティングテーブルを確認する

   ```cisco
   Router>show ip route
   
   Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
          D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
          N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
          E1 - OSPF external type 1, E2 - OSPF external type 2, m - OMP
          n - NAT, Ni - NAT inside, No - NAT outside, Nd - NAT DIA
          i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
          ia - IS-IS inter area, * - candidate default, U - per-user static route
          H - NHRP, G - NHRP registered, g - NHRP registration summary
          o - ODR, P - periodic downloaded static route, l - LISP
          a - application route
          + - replicated route, % - next hop override, p - overrides from PfR
          & - replicated local route overrides by connected

   Gateway of last resort is not set
   
   O     192.168.10.0/24 [110/2] via 192.168.20.1, 00:24:02, GigabitEthernet1
         192.168.20.0/24 is variably subnetted, 2 subnets, 2 masks
   C        192.168.20.0/24 is directly connected, GigabitEthernet1
   L        192.168.20.2/32 is directly connected, GigabitEthernet1
   O     192.168.30.0/24 [110/2] via 192.168.20.1, 00:24:02, GigabitEthernet1
         192.168.40.0/24 is variably subnetted, 2 subnets, 2 masks
   C        192.168.40.0/24 is directly connected, GigabitEthernet2
   L        192.168.40.1/32 is directly connected, GigabitEthernet2
   O     192.168.50.0/24 [110/3] via 192.168.20.1, 00:21:41, GigabitEthernet1
   ```

---

- **グローバル設定モードに移行**
    
    ```plaintext
    # configure terminal
    
    (省略して)
    # conf t
    (config)#
    ```
    
- グローバル設定モードから特権EXECモードのコマンドを実行する: do
    - 例
    
    ```plaintext
    (config)# do show run
    ```
    
- 設定モードを抜ける
    
    ```plaintext
    (config)# exit ! 1階層だけ出る
    (config-router)# end ! 下の階層からも一気に抜ける
    (config)# [Ctrl+Z] ! 下の階層からも一気に抜ける
    ```
    
- **保存**
    
    ```plaintext
    # write
    ```
    
---

### **インターフェイス設定**

1. **インターフェイスを有効化し、IPアドレスを設定**
    
    ```plaintext
    (config)# interface [インターフェイス名]
    (config-if)# ip address [IPアドレス] [サブネットマスク]
    (config-if)# no shutdown
    ```
    
    **例**:
    
    ```plaintext
    interface g1(gigabitethernet1)
    ip address 172.16.0.2 255.255.255.0
    no shutdown
    
    ```
    
2. **インターフェイスの状態を確認**
    
    ```plaintext
    # show ip interface brief
    ```
    
    状態
    
    | 状態 | 意味 |
    | --- | --- |
    | Administratively Down | “shutdown”で無効化されている |
    | Down | 有効であるが信号なし |
    | Up | 有効で信号あり |
    | Err-disabled | エラー、またはループ等のネットワーク的な異常を検知しシステムにより自動的に無効化された。該当Interfaceのshutdown/no shutdownで復旧を試行可能 |

3. **特定の設定を削除する方法**

    ```plaintext
    Router(config)# no [設定コマンド]
    ```

    例
    ```plaintext
    Router(config)# no ip route 192.168.2.0 255.255.255.0 10.0.0.1
    ```
    ---

### **OSPFの設定例**

1. **OSPFプロセスを開始**
    
    ```plaintext
    (config)# router ospf 1
    (config-router)#
    ```
    
2. **ルーターIDを設定**
    
    ```plaintext
    (config-router)# router-id 192.168.1.1
    ```
       - ルーターIDは振らない場合は、有効なループバックインターフェースの中で、最も大きいIPアドレスが振られる。
       - ループバックインターフェースがなければ、有効な物理インターフェースの中で、最も大きいIPアドレス。
       - 後からより大きいIPアドレスを持つインターフェースを追加しても、ルーターIDは自動では変わりません。
    
3. **ネットワークをOSPFに追加**:
    
    ```plaintext
    (config-router)# network 192.168.1.0 0.0.0.255 area 0
    (config-router)# network 192.168.2.0 0.0.0.255 area 1
    ```
    
    - `network 192.168.1.0 0.0.0.255 area 0`: 192.168.1.0/24 のネットワークをエリア 0 に追加。
    - `network 192.168.2.0 0.0.0.255 area 1`: 192.168.2.0/24 のネットワークをエリア 1 に追加。
    
    または有効化したいネットワークのインターフェースで
    
    ```plaintext
    (config-if)# ip ospf 1 area 0
    ```
    

---

### **BGPの設定例**

1. **BGPプロセスを開始**
    
    ```plaintext
    (config)# router bgp 65000
    
    ```
    
2. **ルーターIDを設定**
    
    ```plaintext
    (config-router)# bgp router-id 192.168.1.1
    
    ```
    
3. **隣接ルーターを設定**
    
    ```plaintext
    (config-router)# neighbor 192.168.2.2 remote-as 65001
    
    ```
    
4. **ネットワークを広告**
    
    ```plaintext
    (config-router)# address-family ipv4 (unicast)
    (config-router-af)# network 192.168.1.0 mask 255.255.255.0
    (config-router-af)# network 192.168.3.0 mask 255.255.255.0
    
    ```
    
5. **リディストリビュート設定**
    
    ```plaintext
    (config-router)# address-family ipv4 (unicast)
    (config-router-af)# redistribute connected
    
    ```
    
6. **BGPの状態を確認**
    
    ```plaintext
    # show ip bgp (広告ルート、受信ルートの確認)
    # show ip bgp summary (Neighbor状態と受信ルート数の確認)
    
    ```
    

---

## **VyOS設定**

プロンプト

$: 通常のモード。ルータ向けコマンドとLinuxコマンドの両方が使える

#: 設定モード。

### **基本操作**

- **設定内容を確認**
    
    ```plaintext
    vyos@vyos:~$ show configuration (階層...)
    (省略して)
    vyos@vyos:~$ sh conf
    
    # 設定モード中の場合
    [edit]
    vyos@vyos# show
    ```
    
- **設定モードに移行**
    
    ```plaintext
    vyos@vyos:~$ configure
    [edit]
    vyos@vyos#
    ```
    
    - 設定を追加するとき: setから始める
    - 設定を削除するとき: deleteから始める
- 設定階層の移動
    - interface ethernet eth0の階層に移動したいとき
    
    ```plaintext
    [edit]
    vyos@vyos# edit interface ethernet eth0
    [edit interface ethernet eth0]
    vyos@vyos#
    ```

    - interface ethernet eth0の階層から出たいとき:`exit`
    
    ```plaintext
    [edit interface ethernet eth0]
    vyos@vyos# exit
    [edit]
    vyos@vyos# 
    
    ```
- 設定モードから通常モードのコマンド実行: run
    
    ```plaintext
    [edit]
    vyos@vyos# run sh int
    ```
    
- **設定内容をシステムに適用**
    
    ```plaintext
    vyos@vyos# commit
    ```
    
- 設定内容の保存
    
    ```plaintext
    vyos@vyos# save
    ```
    
- **コマンドのヘルプを表示**
    
    ```plaintext
    ?
    ```

- **ルーティングテーブルを確認する**
    
    ```plaintext
    vyos@vyos:~$ show ip route
    Codes: K - kernel route, C - connected, S - static, R - RIP,
           O - OSPF, I - IS-IS, B - BGP, E - EIGRP, N - NHRP,
           T - Table, v - VNC, V - VNC-Direct, A - Babel, F - PBR,
           f - OpenFabric,
           > - selected route, * - FIB route, q - queued, r - rejected, b - backup
           t - trapped, o - offload failure

    O>* 192.168.10.0/24 [110/2] via 192.168.20.1, eth0, weight 1, 00:01:36
    O   192.168.20.0/24 [110/1] is directly connected, eth0, weight 1, 00:02:26
    C>* 192.168.20.0/24 is directly connected, eth0, 00:14:03
    O>* 192.168.30.0/24 [110/2] via 192.168.20.1, eth0, weight 1, 00:01:36
    O   192.168.40.0/24 [110/1] is directly connected, eth1, weight 1, 00:02:26
    C>* 192.168.40.0/24 is directly connected, eth1, 00:13:06
    O>* 192.168.50.0/24 [110/3] via 192.168.20.1, eth0, weight 1, 00:00:58
    ```

    - 上記のルーティングテーブルの場合、`*`があるルートが現在採用されている。
    - Cは直接接続、OはOSPFによって知った経路。

---

### **インターフェイス設定**

1. **IPアドレスを設定**
    
    ```plaintext
    [edit]
    set interfaces ethernet [インターフェイス名] address [IPアドレス/プレフィックス長]
    ```
    
    例:
    
    ```plaintext
    [edit]
    set interfaces ethernet eth0 address 172.16.0.2/24
    
    ```
    
2. **設定を削除**
    
    ```plaintext
    [edit]
    delete interfaces ethernet [インターフェイス名] address [IPアドレス/プレフィックス長]
    ```
    

---

### **OSPFの設定例**

1. **ルーターIDを設定**
    
    ```plaintext
    [edit]
    set protocols ospf parameter router-id 192.168.1.1
    
    ```
    
2. **ネットワークをOSPFに追加**
    
    ```plaintext
    [edit]
    set protocols ospf area 0 network 192.168.1.0/24
    set protocols ospf area 1 network 192.168.2.0/24
    
    ```
    
3. **Passiveインターフェイスを設定**
    
    ```plaintext
    [edit]
    set protocols ospf interface eth0 passive
    
    ```
    
4. **OSPFを再起動**
    
    ```plaintext
    $ restart ospf
    
    ```
    
5. **OSPF情報を確認**
    
    ```plaintext
    $ show ip ospf
    $ show ip ospf neighbor
    ```
    
    - OSPFの状態
    
    Neighbor関係の状態
    
    | 状態 | 意味 |
    | --- | --- |
    | Down | Down（起動直後） |
    | Init | 初期状態 |
    | 2Way | Neighbor関係確立 |
    
    この後Adjacency(「アジャセンシー」: エリアの中で誰が経路データベースを送信する役割を持つか)の決定を行う（トンネルのような1対1のネットワーク:point-to-pointでは行わない。普通のネットワークはBroadcast)
    
    Adjacencyの状態
    
    | 状態 | 意味 |
    | --- | --- |
    | ExStart | 誰が経路データベースを送る役割を持つか決定中 |
    | Exchange | 経路データベースを交換中 |
    | Loading | 経路データベースを自身に読み込み中 |
    | Full | 経路情報の同期完了 |
    - ExStartで止まっている場合は双方のMTUの一致を確認。一致しない状態でも強制する場合はinterface設定でmtu-ignore
    
- 再配布(redistribute)を行う

    ```plaintext
    [edit]
    vyos@vyos# set protocols ospf redistribute connected
    ```

    - これをエリアの境界線になっているルーターで行うことで、再配布される
---

### **BGPの設定例**

1. **BGPプロセスを開始**
    - プライベート AS は 64512 ～ 65535,4200000000 ～ 4294967294
    - [AS番号の割り当てに関する参考情報](https://www.nic.ad.jp/doc/jpnic-01244.html)
    ```plaintext
    [edit]
    set protocols bgp system-as 65000
    
    ```
    
2. **隣接ルーターを設定**
    
    ```plaintext
    [edit]
    set protocols bgp neighbor 192.168.2.2 remote-as 65001
    
    ```
    
3. **広告するアドレスファミリを設定**
    
    ```plaintext
    [edit]
    set protocols bgp neighbor 192.168.2.2 address-family ipv4-unicast
    ```
    
4. **ネットワークを広告**
    
    ```plaintext
    [edit]
    set protocols bgp address-family ipv4-unicast network 192.168.1.0/24
    set protocols bgp address-family ipv4-unicast network 192.168.3.0/24
    
    ```
    
5. **再配布設定**
    - connectedのルートをBGPで流す
    
    ```plaintext
    [edit]
    set protocols bgp address-family ipv4-unicast redistribute connected
    ```
    
6. **BGPの状態を確認**
    
    ```plaintext
    $ show ip bgp # 広告・受信ルートの確認
    $ show bgp summary # Neighbor状態と受信経路数の確認
    ```
    
    - BGPの状態
    
    | 状態 | 意味 |
    | --- | --- |
    | Idle | 設定は存在するが接続は試行されていない |
    | Connect | TCP接続完了待ち |
    | Active | TCP接続試行中（Connectが失敗した場合にもこの状態となる） |
    | OpenSent | BGP接続準備中 |
    | OpenConfirm | BGP接続準備中 |
    | Established | BGP接続確立 |

---

### BGPのソフトリセット方法

- 配布経路の増加と減少にかかわらない設定変更(route-mapなど)をしたときはSoft Resetが必要
- Ciscoの場合

```plaintext
# clear ip bgp <Neighbor IP> soft
```

- VyOSの場合

```plaintext
$ reset ip bgp <Neighbor IP> soft
```

---

## **注意事項**

- 設定後は必ず保存コマンドを実行すること。
    - **Cisco**: `write`
    - **VyOS**: `save`
- 必要に応じて設定内容を確認し、不要なミスを防ぐ。

---

---

# ルーティングテーブルの見方

[ルーティングテーブルの見方](https://github.com/hika138/tucc-ictsc/wiki/%E3%83%AB%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%81%AE%E8%A6%8B%E6%96%B9)
***

***
