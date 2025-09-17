殆どの設定変更はrootになってから行う

`sudo -s` か `su` でrootになろう

## 基本的なファイル操作

- `ls`
ファイルやディレクトリの一覧を表示します。

```bash
ls -l
```

- `cd`
ディレクトリを変更します。

```bash
cd /path/to/directory
```

- `cp`
ファイルやディレクトリをコピーします。ディレクトリの場合は（-r）

```bash
cp source.txt destination.txt
```

- `mv`
ファイルやディレクトリを移動します。ディレクトリの場合は（-r）

```bash
mv source.txt destination.txt
```

- `rm`
ファイルやディレクトリを削除します。ディレクトリの場合は（-r）強制的に削除（-f）

```bash
rm file.txt
```

- `find`
ファイルを検索します。

```bash
find /path/to/search -name "filename"
```

- `cat`
ファイルの内容を表示します。

```bash
cat file.txt
```

- `grep`
ファイル内で文字列を検索します。

```bash
grep "pattern" file.txt
```
`-H`オプションでどのファイルに書いてあるか、`-n`オプションで何行目に書いてあるかが出力される。  
grep の検索パターンの部分では正規表現が使えます。(`-E`オプションで拡張正規表現も使える)  
grep のファイル指定の部分ではワイルドカードが使えます。(例：`./*.txt`拡張子txtのファイルすべてを検索する)  
```bash
harum@harum-laptop:~$ grep -Hn "goo" ./*
./abc.log:1:google.com
./sample.txt:5:google
./sample.txt:6:gooogle
```

- `nano`
テキストファイルを編集します。

```bash
nano file.txt
```

- `touch`
新しいファイルを作成します（既存ファイルのタイムスタンプも変更可能）。

```bash
touch newfile.txt
```

- `head`
ファイルの先頭部分を表示します。デフォルトは10行表示されます。

```bash
head file.txt
```

- `tail`
ファイルの末尾部分を表示します。デフォルトは10行表示されます

```bash
tail file.txt
```

## システム操作・管理

- `sudo systemctl start <service>`
サービスを起動します。

```bash
sudo systemctl start smb
```

- `sudo systemctl enable <service>`
サービスを自動起動するように設定します。

```bash
sudo systemctl enable smb
```

- `sudo systemctl status <service>`
サービスの現在の状態を表示します。

```bash
sudo systemctl status smb
```

- `sudo systemctl restart <service>`
サービスを再起動します。

```bash
sudo systemctl restart smb
```

- `ssh`
リモートマシンに接続します。

```bash
ssh user@hostname
```

- `quota`
ユーザーのディスク使用量の制限を確認します。

```bash
quota -v username
```

- `export`
環境変数を設定します。

```bash
export PATH=$PATH:/new/path
```

- `alias`
よく使うコマンドのエイリアスを設定します。

```bash
alias ll='ls -l'
alias gs='git status'
alias h='history'
```

- `uptime`
システムの稼働時間、ロードアベレージを表示します。

```bash
uptime
```

- `dmesg`
カーネルのメッセージを表示します。

```bash
dmesg
```

## パーミッションと所有者

- `chmod`
ファイルやディレクトリのパーミッションを変更します。

```bash
chmod 755 file.txt
```

- `chown`
ファイルやディレクトリの所有者とグループを変更します。

```bash
sudo chown user:group file.txt
```

- `chgrp`
ファイルやディレクトリのグループを変更します。

```bash
sudo chgrp groupname file.txt
```

- `umask`
新しく作成するファイルのデフォルトパーミッションを設定します。022と設定した場合、777-022=755が設定される。

```bash
umask 022
```

## アーカイブと圧縮

- `tar`
アーカイブファイルを作成・解凍します。

```bash
tar -czvf archive.tar.gz /path/to/directory
tar -xvf archive.tar.gz
```

- `gzip`
ファイルを圧縮します。

```bash
gzip file.txt
```

- `gunzip`
圧縮ファイルを解凍します。

```bash
gunzip file.txt.gz
```

- `zip`
ファイルやディレクトリを圧縮します。

```bash
zip archive.zip file.txt
```

- `unzip`
zipファイルを解凍します。

```bash
unzip archive.zip
```

## ネットワーク操作

- `ping`
ネットワーク接続をテストします。

```bash
ping google.com
```

- `ifconfig`
ネットワークインターフェースの設定を表示・変更します。

```bash
ifconfig
```

- `ip`
ネットワーク設定を管理します。`ip addr` でIPアドレス、`ip route` でルーティングを確認できます。

```bash
ip addr
ip route
```

- `netstat`
ネットワークの状態や接続情報を表示します。

```bash
netstat -tuln
```

- `traceroute`
ネットワーク経路を追跡します。

```bash
traceroute google.com
```

- `curl`
URLを指定してデータを転送します。

```bash
curl <http://example.com>
```

- `wget`
ファイルをダウンロードします。

```bash
wget <http://example.com/file.txt>
```

- `nmcli` 
ネットワーク状態の一覧を確認

```bash
nmcli
```

- `nmcli connection` 
コネクションの状態を確認

```bash
nmcli connecti
```

- `nmcli device` 
デバイスの状態を確認

```bash
nmcli device
```

- `nmcli connection {up|down} {コネクション名}` 
コネクションを有効化／無効化
- `nmcli connection add type ethernet con-name {コネクション名} ifname {デバイス名}` 
イーサネットコネクションを作成(IPv4/v6自動、自動接続)
- `nmcli connection show {コネクション名}`
コネクションの設定値を確認
- `nmcli connection modify {コネクション名} ipv4.method manual ipv4.addresses {アドレス}`
IPv4アドレスを手動で設定
- `nmcli connection modify {コネクション名} ipv4.gateway {アドレス}` 
IPv4デフォルトゲートウェイを設定
- `nmcli connection modify {コネクション名} connection.autoconnect no` 
コネクションの自動接続を解除
- `nmcli device wifi connect {SSID} [password パス] [ifname デバイス名] [con-name コネクション名]`
無線コネクションを作成
- `nmcli general hostname` 
現在のホスト名の確認
- `nmcli general hostname {ホスト名}` 
ホスト名の変更

## システム設定

- `hostname`
システムのホスト名を表示・設定します。要root権限！

```bash
hostname
sudo hostname new-hostname
```

- `grub`
GRUBブートローダの設定を変更します。要root権限！

```bash
sudo nano /etc/default/grub
sudo update-grub
```

- `visudo`  /etc/sudoersを安全に編集します。要root権限！

```bash
sudo visudo
```

## 高度なコマンド

- `dd`
ディスクやパーティションのバックアップ・復元を行います。

```bash
sudo dd if=/dev/sda of=/path/to/backup.img bs=4M
```

- `iptables`
ネットワークのフィルタリングを設定します。

```jsx
表示
iptables -nvL
ip6tables -nvL (IPv6)
```

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

```jsx

-p プロトコル(TCP/UDP/...)
-s Source アドレス
-d Destination アドレス
--sport Source Port
--dport Destination Port
-j アクション(ACCEPT/DROP/REJECT/その他独自に作成したchain名/RETURN/...)
```

- `ufw` iptablesの簡易インターフェースでファイアウォール設定を管理します。

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

- `rsync`
ファイルやディレクトリのバックアップや同期を行います。

```bash
rsync -avz /source /destination
```

`journalctl` コマンド

- `journalctl`
ジャーナルの全ログを表示します。

```bash
journalctl

```

- `journalctl -e`
ジャーナルの最新のログエントリを表示します。

```bash
journalctl -e
```

- `journalctl -f`
ログをリアルタイムで監視します。

```bash
journalctl -f
```

- `journalctl -u <service>`
特定のサービスに関連するログを表示します。

```bash
journalctl -u smb
```

- `journalctl -p <priority>`
特定の優先度レベルのログのみを表示します。

```bash
journalctl -p err
```

- `journalctl --since "YYYY-MM-DD HH:MM:SS"`
指定した日時からのログを表示します。

```bash
journalctl --since "2024-12-06 12:00:00"
```

---

**基本的な正規表現**

| 構文 | 説明 | 例 |
| --- | --- | --- |
| . | 任意の1文字（改行以外） | a.c → abc, axc |
| ^ | 行の先頭を指定 | ^abc → abcdef（先頭一致） |
| $ | 行の末尾を指定 | abc$ →afafaaabc（末尾一致） |
| * | 直前の文字が0回以上繰り返し | ab* → a, ab, abb |
| {n} | 直前の文字がちょうどn回繰り返し | a{3} → aaa |
| [] | 指定した文字セットに一致 | [abc] → a, b, c |
| [^] | 指定した文字セット以外に一致 | [^abc] → d, e, ... |


**拡張正規表現**

grepで使う際は-Eオプションをつけて使用する。

| 構文 | 説明 | 例 |
| --- | --- | --- |
| + | 直前の文字が1回以上繰り返し | ab+ → ab, abb |
| ? | 直前の文字が0回または1回繰り返し | ab? → a, ab |
| {n,} | 直前の文字がn回以上繰り返し | a{2,} → aa, aaa, ... |
| {n,m} | 直前の文字がn回からm回繰り返し | a{2,4} → aa, aaa, aaaa |
| \| | OR条件 |
| () | グループ化 | (ab)+ → ab, abab |

---