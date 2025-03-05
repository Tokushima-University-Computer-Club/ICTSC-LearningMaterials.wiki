## MySQL

`/etc/mysql`: 設定ファイルのディレクトリ

```plaintext
|-- conf.d
|   |-- mysql.cnf
|   `-- mysqldump.cnf
|-- debian-start
|-- debian.cnf
|-- my.cnf -> /etc/alternatives/my.cnf
|-- my.cnf.fallback
|-- mysql.cnf
`-- mysql.conf.d
    |-- mysql.cnf <- MySQLクライアントの設定
    `-- mysqld.cnf <- MySQLサーバの設定
```

## Samba

/etc/samba

```plaintext
.
├── gdbcommands
├── smb.conf <- 設定ファイル
└── tls
```

## Nginx

`/etc/nginx/` 

```plaintext
.
├── nginx.conf <- 設定ファイル
├── conf.d <- 個々のサーバの設定ファイル
		└── default.conf <- リスニングポートなどのwebサーバの具体的な設定
├── sites-available
└── sites-enabled
```

## Apache
`/etc/apache2`(旧:/etc/httpd)
```plaintext
.
├── apache2.conf <-メイン設定ファイル
├── conf-available <-利用可能な追加設定ファイル(デフォルトでは無効)
├── conf-enabled <-有効化された設定ファイルのシンボリックリンクが配置されている
├── envvars <-環境変数の設定
├── magic
├── mods-available
├── mods-enabled
├── ports.conf <-使用するポートの設定
├── sites-available <- 利用可能な仮想ホスト設定（デフォルトでは無効）
└── sites-enabled  <- 有効化された仮想ホスト設定のシンボリックリンク
```

## bind

`/etc/bind`(旧: /etc/named) 

```plaintext
.
├── bind.keys <- トラストアンカはここにある
├── db.0
├── db.127
├── db.255
├── db.empty
├── db.local
├── named.conf <- 設定ファイル(トップレベル。下のnamed.confを読み込む)
├── named.conf.default-zones <- db.*のゾーン定義
├── named.conf.local <- ここに自分のゾーン定義とその設定を書く
├── named.conf.options <- サーバの動作設定をここに書く
├── rndc.key <- 外部bindサーバの制御用の認証キーを書く
└── zones.rfc1918 <- プライベートIPに対する逆引きゾーンの定義(named.conf.localで有効化している場合)
```

## ufw

```plaintext
.
├── after6.rules <- user.rulesの後に読み込むルールv6
├── after.init
├── after.rules <- user.rulesの後に読み込むルール
├── applications.d <-アプリケーションが使うポートをまとめて定義できる
│   ├── apache2-utils.ufw.profile
│   ├── nginx
│   ├── openssh-server
│   └── squid
├── before6.rules <- user.rulesの前に読み込むルールv6(ICMPなど)
├── before.init
├── before.rules <- user.rulesの前に読み込むルール(ICMPなど)
├── sysctl.conf <- ファイアウォールに関連するカーネルパラメータ設定
├── ufw.conf <- 有効・無効とログレベルの設定
├── user6.rules <- ユーザが設定したルール(v6)
└── user.rules <- ユーザが設定したルール

```

## iptables

`/etc/iptables` 

※ufwで設定している場合はここには保存されない

```plaintext
.
├── rules.v4 <- 保存したIPv4ルール一覧
└── rules.v6 <- 保存したIPv6ルール一覧
```

## apt

`/etc/apt`

```plaintext
.
├── apt.conf.d <- aptの設定。数値が高いほど後で読み込まれるので優先順位が高い。即時適用
│   ├── 01autoremove
│   ├── 01-vendor-ubuntu
│   ├── 10periodic
│   ├── 15update-stamp
│   ├── 20apt-esm-hook.conf
│   ├── 20archive
│   ├── 20auto-upgrades
│   ├── 20auto-upgrades.ucf-dist
│   ├── 20packagekit
│   ├── 20snapd.conf
│   ├── 50appstream
│   ├── 50command-not-found
│   ├── 50unattended-upgrades
│   ├── 70debconf
│   ├── 99needrestart
│   └── 99update-notifier
├── auth.conf.d
├── keyrings
├── preferences.d
│   ├── ubuntu-pro-esm-apps
│   └── ubuntu-pro-esm-infra
├── sources.list <- Ubuntu22.04までのパッケージソース一覧
├── sources.list.d　<- Ubuntu24.04からのパッケージソース一覧
│   ├── ubuntu.sources
│   ├── zabbix.list
│   └── zabbix-tools.list
└── trusted.gpg.d <- 正当なリポジトリを証明する鍵のフォルダ
    ├── ubuntu-keyring-2012-cdimage.gpg
    ├── ubuntu-keyring-2018-archive.gpg
    ├── zabbix-official-repo-apr2024.gpg
    ├── zabbix-official-repo.gpg
    └── zabbix-tools.gpg

```

## SSH

```plaintext
/etc/ssh
├── sshd_config  <- SSHサーバーの設定ファイル(どのポートを使うか,パスワードでログインを許可するかなど)
└── ssh_config <- クライアントの設定ファイル(特定のサーバに接続するときはこの鍵を使用するなど）

~/.ssh
├── config　        <- 各ユーザーが自由に設定を変更できるクライアント用ファイル
├── id_rsa(ecdsa).pub      <- サーバーに渡す鍵(公開鍵)
├── id_rsa(ecdsa)          <- 秘密鍵
├── authorized_keys <- サーバーが受け入れる公開鍵を保存するファイル
└── known_hosts     <- 過去に接続したサーバーの情報を保存するファイル
			
```

## postfix

`/etc/postfix` 

```plaintext
.
├── dynamicmaps.cf
├── dynamicmaps.cf.d
├── main.cf <- 主な設定
├── main.cf.proto
├── makedefs.out -> /usr/share/postfix/makedefs.out
├── master.cf <- 各種backgroundサービスの設定
├── master.cf.proto
├── postfix-files
├── postfix-files.d
│   └── ldap.files
├── postfix-script
├── post-install
└── sasl

```

## dovecot

`/etc/dovecot`

```plaintext
.
├── conf.d <- 設定ファイルフォルダ。数値の高いものが後に読み込まれ優先順位が高い
│   ├── 10-auth.conf <- 認証方式の指定。.conf.extの読み込みはここでやる
│   ├── 10-director.conf
│   ├── 10-logging.conf
│   ├── 10-mail.conf
│   ├── 10-master.conf
│   ├── 10-ssl.conf
│   ├── 10-tcpwrapper.conf
│   ├── 15-lda.conf
│   ├── 15-mailboxes.conf
│   ├── 20-imap.conf
│   ├── 90-acl.conf
│   ├── 90-plugin.conf
│   ├── 90-quota.conf
│   ├── auth-checkpassword.conf.ext
│   ├── auth-deny.conf.ext
│   ├── auth-dict.conf.ext
│   ├── auth-ldap.conf.ext
│   ├── auth-master.conf.ext
│   ├── auth-passwdfile.conf.ext
│   ├── auth-sql.conf.ext
│   ├── auth-static.conf.ext
│   └── auth-system.conf.ext
├── dovecot.conf 
├── dovecot-dict-auth.conf.ext
├── dovecot-dict-sql.conf.ext
├── dovecot-ldap.conf.ext
├── dovecot-sql.conf.ext
├── private
│   ├── dovecot.key -> /etc/ssl/private/ssl-cert-snakeoil.key
│   └── dovecot.pem -> /etc/ssl/certs/ssl-cert-snakeoil.pem
└── users
```

## kea-dhcp

```plaintext
.
├── kea-ctrl-agent.conf
├── kea-dhcp-ddns.conf
├── kea-dhcp4.conf <- DHCPv4サーバの設定
├── kea-dhcp6.conf <- DHCPv6サーバの設定
└── keactrl.conf
```