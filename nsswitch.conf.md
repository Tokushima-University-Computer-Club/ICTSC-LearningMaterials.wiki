**名前解決やユーザー認証などの情報をどのデータベースから取得するかを設定するファイル**

## **1. 役割**

Linux や UNIX 系のシステムでは、**ホスト名の解決** や **ユーザー認証** などの情報を、複数のデータソース（ファイル、DNS、LDAP など）から取得できます。

`/etc/nsswitch.conf` は、それらのデータソースの優先順位を指定する設定ファイルです。

## **2. 設定ファイルの場所**

```
/etc/nsswitch.conf
```

## **3. 設定の例**

`/etc/nsswitch.conf` の内容の一例：
```
passwd:     files systemd
group:      files systemd
shadow:     files
hosts:      files dns
networks:   files dns
services:   files
protocols:  files
rpc:        files
ethers:     files
netgroup:   nis
```

## **4. 各設定の説明**

| 設定項目 | 役割 | 例におけるデータソース |
| --- | --- | --- |
| `passwd` | ユーザー情報の取得 | `/etc/passwd`（`files`）、`systemd` |
| `group` | グループ情報の取得 | `/etc/group`（`files`）、`systemd` |
| `shadow` | パスワード情報の取得 | `/etc/shadow`（`files`） |
| `hosts` | ホスト名解決 | `/etc/hosts`（`files`）、DNS（`dns`） |
| `networks` | ネットワーク情報 | `/etc/networks`（`files`）、DNS（`dns`） |
| `services` | サービス情報の取得 | `/etc/services`（`files`） |
| `protocols` | プロトコル情報 | `/etc/protocols`（`files`） |
| `rpc` | RPC サービス情報 | `/etc/rpc`（`files`） |
| `ethers` | イーサネットアドレス情報 | `/etc/ethers`（`files`） |
| `netgroup` | ネットグループ情報 | `nis`（Network Information Service） |

## **5. データソースの種類**

`nsswitch.conf` では、以下のようなデータソースを指定できます。

| データソース | 説明 |
| --- | --- |
| `files` | `/etc/passwd`, `/etc/group`, `/etc/hosts` などのローカルファイル |
| `dns` | DNS サーバーを使用（`hosts` に指定する） |
| `nis` | Network Information Service（NIS） |
| `nisplus` | NIS+（現在はほぼ使われない） |
| `ldap` | LDAP ディレクトリサーバー |
| `systemd` | `systemd` のユーザー・グループ管理 |
| `db` | Berkeley DB |
| `compat` | 互換モード（`+` や `-` を使用する `/etc/passwd` 形式） |

## **6. 動作の優先順位**

設定では、データソースをスペース区切りで並べて指定し、**左から順に検索** されます。

例えば、

```
hosts: files dns
```

の場合、

1. `/etc/hosts` を先に検索
2. `/etc/hosts` にない場合、DNS に問い合わせ

## **7. 特定のデータソースの無効化**

データソースの後に `[NOTFOUND=return]` を追加すると、それ以降の検索を中止できます。

例えば、`passwd` の検索順序を以下のようにすると：

```bash
passwd: files [NOTFOUND=return] ldap
```

- `/etc/passwd` に存在しない場合、LDAP を**検索しない** で終了する。

## **8. `nsswitch.conf` の確認コマンド**

現在の設定を確認するには、`getent` コマンドを使う：

```bash
getent passwd <ユーザー名>   # ユーザー情報を確認
getent group <グループ名>   # グループ情報を確認
getent hosts example.com    # ホスト名解決を確認
```

このコマンドは、`nsswitch.conf` の設定に従ってデータを取得します。

## **9. まとめ**

- `/etc/nsswitch.conf` は、**名前解決や認証情報の取得先を制御する設定ファイル**。
- `files`, `dns`, `ldap` などのデータソースを指定できる。
- `hosts: files dns` のように順番を指定し、**先に見つかったデータが優先** される。
- `getent` コマンドで設定を確認できる。

**システムのユーザー認証やネットワーク設定をカスタマイズする際に重要なファイル** なので、適切に設定することが大切