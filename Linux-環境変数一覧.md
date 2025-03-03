```bash
# ユーザー関連の環境変数
USER            # 現在ログインしているユーザーの名前
HOME            # ユーザーのホームディレクトリ
LOGNAME         # ログイン名（USER と同様）
SHELL           # 現在使用しているシェルのパス
MAIL            # ユーザーのメールボックスの場所
LANG            # 使用する言語とロケール
LC_*            # ロケール関連（例: LC_TIME, LC_CTYPE）
PATH            # 実行可能ファイルを検索するディレクトリのリスト
PWD             # 現在の作業ディレクトリ
OLDPWD          # 直前の作業ディレクトリ
HISTSIZE        # コマンド履歴の最大数
HISTFILE        # コマンド履歴ファイル
HISTCONTROL     # コマンド履歴の管理方法
EDITOR          # デフォルトのテキストエディタ
VISUAL          # ビジュアルエディタ（EDITORの代替）
HISTIGNORE      # 履歴に保存しないコマンドのリスト

# システム関連の環境変数
HOSTNAME        # ホスト名
HOSTTYPE        # ホストシステムの種類
ARCH            # マシンのアーキテクチャ（例: x86_64）
OSTYPE          # オペレーティングシステムの種類
MACHTYPE        # マシンのタイプ
PROCESSOR       # プロセッサの種類
TERM            # 使用している端末の種類
TERM_PROGRAM    # 使用している端末プログラム
TIMEZONE        # タイムゾーン
TZ              # タイムゾーン設定
USERGROUP       # ユーザーのグループ名
UID             # ユーザーID
GID             # グループID

# シェル関連の環境変数
BASH_VERSION    # Bashのバージョン
BASH_ENV        # Bashの環境設定ファイル
PS1             # プロンプトの設定（主にコマンドライン）
PS2             # 続きのプロンプト
PS4             # デバッグプロンプト
PROMPT_COMMAND  # プロンプト表示前に実行されるコマンド
IFS             # フィールド区切り文字（入力の区切り文字）
FUNCNAME        # 現在実行中の関数名
SHLVL           # シェルの階層レベル
LINENO          # コマンドの行番号（エラーメッセージ用）

# システムパス関連の環境変数
PATH            # 実行可能ファイルを検索するディレクトリのリスト
MANPATH         # man コマンドの検索パス
LD_LIBRARY_PATH # 共有ライブラリの検索パス
LIBRARY_PATH    # 一般的なライブラリの検索パス
CPATH           # C言語のヘッダーファイルの検索パス
PYTHONPATH      # Pythonのモジュール検索パス
CLASSPATH       # Javaのクラスパス

# ネットワーク関連の環境変数
HOST            # ネットワーク上でのホスト名
DOMAIN          # ドメイン名
SERVER          # サーバーのホスト名
NISDOMAIN       # NIS（Network Information Service）ドメイン名
SSH_AUTH_SOCK   # SSH認証ソケットのパス
SSH_CLIENT      # SSHクライアントの接続情報（IPアドレス、ポート）
SSH_TTY         # 現在のSSHセッションの端末名
http_proxy      # HTTPプロキシの設定
https_proxy     # HTTPSプロキシの設定
ftp_proxy       # FTPプロキシの設定

# プログラム実行関連の環境変数
LD_PRELOAD      # 実行時に読み込む共有ライブラリの指定
LD_LIBRARY_PATH # 実行時のライブラリ検索パス
TMPDIR          # 一時ファイルの格納ディレクトリ
TEMP            # 一時ファイルの格納ディレクトリ（Windows向け）
TMP             # 一時ファイルの格納ディレクトリ
SUDO_USER       # sudo 実行時の元のユーザー名
SUDO_UID        # sudo 実行時の元のユーザーID
SUDO_GID        # sudo 実行時の元のグループID

# デバッグ関連の環境変数
DEBUG           # デバッグ情報の出力制御
GDBVER          # GDB（GNU Debugger）のバージョン
COLUMNS         # 端末の列数（コマンドの出力の整形に使う）
LINES           # 端末の行数（コマンドの出力の整形に使う）

# その他
MAILCHECK       # 新しいメールが届いたかどうかのチェック間隔
SHELL           # シェルのパス
HOMEDIR         # ホームディレクトリ（古いバージョンの設定）

```