K8sは子ページも見てね！！！

## Docker

### コンテナ・イメージ管理

- 稼働中のコンテナ一覧: `docker ps`
- 全コンテナ一覧 (停止中含む): `docker ps -a`
- イメージ一覧: `docker images`
- 容量確認: `docker system df`
- 不要なデータのクリーンアップ: `docker system prune`

### イメージ操作

- イメージビルド: `docker build -t <イメージ名> .`
- イメージ削除: `docker rmi <イメージ名>`
- イメージを別名で保存: `docker tag <イメージID> <新しい名前:タグ>`
- イメージをファイルとして保存: `docker save -o <ファイル名>.tar <イメージ名>`
- ファイルからイメージをロード: `docker load -i <ファイル名>.tar`

### コンテナ操作

- コンテナ起動 (対話型): `docker run -it <イメージ名>`
- バックグラウンドで起動: `docker run -d -p <ホストポート>:<コンテナポート> --name <コンテナ名> <イメージ名>`
    - 例: `docker run -d -p 8080:80 --name nginx nginx`
- コンテナ停止: `docker stop <コンテナ名>`
- コンテナ再起動: `docker restart <コンテナ名>`
- コンテナ削除: `docker rm <コンテナ名>`
- コンテナのログ確認: `docker logs <コンテナ名>`
- コンテナのリソース状況確認: `docker stats`
- コンテナに入る (シェル起動): `docker exec -it <コンテナ名> /bin/bash`

### ネットワーク操作

- ネットワーク一覧表示: `docker network ls`
- カスタムネットワーク作成: `docker network create <ネットワーク名>`
- コンテナを特定ネットワークで起動: `docker run --network <ネットワーク名> <イメージ名>`
- ネットワーク削除: `docker network rm <ネットワーク名>`

---

## Docker Compose

### インストール確認

- バージョン確認: `docker-compose version`

### 基本操作

- サービス起動: `docker compose up -d`
- サービス状態確認: `docker compose ps`
- サービス停止と削除: `docker compose down`
- サービス構成の再ビルド: `docker compose up --build -d`
- ログ確認: `docker compose logs`
- 特定のサービスのログ確認: `docker compose logs <サービス名>`

---

## Kubernetes

K8sは子ページも見てね！！！

[K8sコマンド詳細解説-状態確認編](Docker%E3%81%A8Kubernetes%20%E8%A9%B3%E7%B4%B0%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%88%E3%82%99%E3%81%BE%E3%81%A8%E3%82%81%20154621560b5c8165a41ed0fa12d0806d/K8s%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%88%E3%82%99%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC-%E7%8A%B6%E6%85%8B%E7%A2%BA%E8%AA%8D%E7%B7%A8%20154621560b5c804b8b30fbcbb7b60974.md)

[K8sマニフェスト作成手順](Docker%E3%81%A8Kubernetes%20%E8%A9%B3%E7%B4%B0%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%88%E3%82%99%E3%81%BE%E3%81%A8%E3%82%81%20154621560b5c8165a41ed0fa12d0806d/K8s%E3%83%9E%E3%83%8B%E3%83%95%E3%82%A7%E3%82%B9%E3%83%88%E4%BD%9C%E6%88%90%E6%89%8B%E9%A0%86%20154621560b5c80ab887dfcf330b15215.md)

### 基本情報確認

- クラスタ情報確認: `kubectl cluster-info`
- ノード一覧表示: `kubectl get nodes`
- ノード詳細情報: `kubectl describe node <ノード名>`

### リソース操作

- リソース一覧表示
    - ポッド: `kubectl get pods`
    - デプロイメント: `kubectl get deployments`
    - サービス: `kubectl get services`
    - ConfigMap: `kubectl get configmaps`
    - Secret: `kubectl get secrets`
- リソース作成: `kubectl apply -f <マニフェストファイル>`
- リソース削除: `kubectl delete -f <マニフェストファイル>`
- 特定のリソース削除: `kubectl delete <リソースタイプ> <名前>`
    - 例: `kubectl delete pod my-pod`

### デバッグ・ログ操作

- ポッドのログ表示: `kubectl logs <ポッド名>`
- ログの継続表示: `kubectl logs -f <ポッド名>`
- ポッド詳細確認: `kubectl describe pod <ポッド名>`
- すべてのネームスペースのリソース表示: `kubectl get pods -A`

### スケール操作

- デプロイメントのレプリカ数変更: `kubectl scale deployment <デプロイメント名> --replicas=<レプリカ数>`
- オートスケーリング設定: `kubectl autoscale deployment <デプロイメント名> --min=<最小数> --max=<最大数> --cpu-percent=<使用率>`

### ポートフォワード

- ローカルポートにポッドのポートをフォワード: `kubectl port-forward <ポッド名> <ローカルポート>:<ポッドポート>`

### コンテキスト・ネームスペース操作

- 現在のコンテキスト確認: `kubectl config current-context`
- 使用可能なコンテキスト一覧表示: `kubectl config get-contexts`
- コンテキスト切り替え: `kubectl config use-context <コンテキスト名>`
- ネームスペース指定: `kubectl get pods -n <ネームスペース名>`

### その他

- リソース構成をYAML形式で出力: `kubectl get <リソースタイプ> <名前> -o yaml`
- リソースの状態確認: `kubectl get events`

---