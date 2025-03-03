

## 状態一覧の表示

`kubectl get` を使う。

## podの状態確認

```jsx
ryota@ubuntu-k8s:~$ kubectl get pods
NAME                                  READY   STATUS    RESTARTS   AGE
ryosuke-deployment-7dff6c7486-hk7h4   1/1     Running   3          21d
ryosuke-deployment-7dff6c7486-nc9kc   1/1     Running   3          21d
```

特に引数の指定がない場合、namespaceが”default”のpodのみが表示される。全てのnamespaceのpodを表示する場合は -A, —all-namespaces

```jsx
ryota@ubuntu-k8s:~$ kubectl get pods -A
NAMESPACE              NAME                                                    READY   STATUS    RESTARTS        AGE
default                ryosuke-deployment-7dff6c7486-hk7h4                     1/1     Running   3               21d
default                ryosuke-deployment-7dff6c7486-nc9kc                     1/1     Running   3               21d
kube-flannel           kube-flannel-ds-6l7b2                                   1/1     Running   16 (5d5h ago)   61d
kube-flannel           kube-flannel-ds-7sjgd                                   1/1     Running   16 (5d5h ago)   61d
kube-flannel           kube-flannel-ds-vw7gp                                   1/1     Running   14 (5d5h ago)   61d
kube-system            coredns-7c65d6cfc9-8jgf2                                1/1     Running   5               32d
kube-system            coredns-7c65d6cfc9-lvf2d                                1/1     Running   5               32d
kube-system            etcd-ubuntu-k8s                                         1/1     Running   12              61d
kube-system            kube-apiserver-ubuntu-k8s                               1/1     Running   5               32d
kube-system            kube-controller-manager-ubuntu-k8s                      1/1     Running   8               32d
kube-system            kube-proxy-b6mmq                                        1/1     Running   5               32d
kube-system            kube-proxy-jl2ph                                        1/1     Running   5               32d
kube-system            kube-proxy-p9mrj                                        1/1     Running   5               32d
kube-system            kube-scheduler-ubuntu-k8s                               1/1     Running   8               32d
kubernetes-dashboard   kubernetes-dashboard-api-65bd49d567-qt6j2               1/1     Running   5               32d
kubernetes-dashboard   kubernetes-dashboard-auth-67b559cc46-5cpxz              1/1     Running   5               32d
kubernetes-dashboard   kubernetes-dashboard-kong-57d45c4f69-bphml              1/1     Running   5               32d
kubernetes-dashboard   kubernetes-dashboard-metrics-scraper-74bcb4f94d-m5fjr   1/1     Running   5               32d
kubernetes-dashboard   kubernetes-dashboard-web-7f56d9bdff-glccf               1/1     Running   5               32d
```

`-o wide` でさらに多くの情報を出力する。

```jsx
ryota@ubuntu-k8s:~$ kubectl get pods -o wide
NAME                                  READY   STATUS    RESTARTS   AGE   IP            NODE            NOMINATED NODE   READINESS GATES
ryosuke-deployment-7dff6c7486-hk7h4   1/1     Running   3          21d   10.244.1.53   ubuntu-k8s-w1   <none>           <none>
ryosuke-deployment-7dff6c7486-nc9kc   1/1     Running   3          21d   10.244.2.32   ubuntu-k8s-w2   <none>           <none>
```

## Serviceの状態確認

```jsx
ryota@ubuntu-k8s:~$ kubectl get svc
NAME                 TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
harum-apache         LoadBalancer   10.97.195.87    <pending>     80:30087/TCP   49d
haruto-apache        LoadBalancer   10.98.27.132    <pending>     80:31639/TCP   49d
hika-apache          LoadBalancer   10.111.55.77    <pending>     80:31949/TCP   49d
kubernetes           ClusterIP      10.96.0.1       <none>        443/TCP        61d
ryosuke-deployment   LoadBalancer   10.97.45.140    <pending>     80:31698/TCP   21d
ryota-apache         LoadBalancer   10.96.201.10    <pending>     80:32326/TCP   49d
test-nginx           LoadBalancer   10.104.64.162   <pending>     80:32751/TCP   49d

ryota@ubuntu-k8s:~$ kubectl get service -o wide
NAME                 TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE   SELECTOR
harum-apache         LoadBalancer   10.97.195.87    <pending>     80:30087/TCP   49d   run=harum-apache
haruto-apache        LoadBalancer   10.98.27.132    <pending>     80:31639/TCP   49d   run=haruto-apache
hika-apache          LoadBalancer   10.111.55.77    <pending>     80:31949/TCP   49d   run=hika-apache
kubernetes           ClusterIP      10.96.0.1       <none>        443/TCP        61d   <none>
ryosuke-deployment   LoadBalancer   10.97.45.140    <pending>     80:31698/TCP   21d   app=ryosuke-deployment
ryota-apache         LoadBalancer   10.96.201.10    <pending>     80:32326/TCP   49d   run=ryota-apache
test-nginx           LoadBalancer   10.104.64.162   <pending>     80:32751/TCP   49d   app=test-nginx
```

外部接続を意図するサービスはTypeがLoadBalancerになっていることを確認する。

ポート番号は<コンテナのポート番号>:<外部ポート番号>

ポート番号のランダムはExternalTrafficPolicyを変更することで解除できるかも？未検証。

## Deploymentの状態確認

`kubectl get deployments.apps` （deployments.appsはdeployと省略可）

```jsx
ryota@ubuntu-k8s:~$ kubectl get deployments.apps
NAME                 READY   UP-TO-DATE   AVAILABLE   AGE
ryosuke-deployment   2/2     2            2           21d
test-nginx           0/0     0            0           61d

ryota@ubuntu-k8s:~$ kubectl get deployments.apps -o wide
NAME                 READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS   IMAGES         SELECTOR
ryosuke-deployment   2/2     2            2           21d   nginx        nginx          app=ryosuke-deployment
test-nginx           0/0     0            0           61d   nginx        nginx:latest   app=test-nginx
```

## Nodeの状態確認

```jsx
ryota@ubuntu-k8s:~$ kubectl get nodes
NAME            STATUS   ROLES           AGE   VERSION
ubuntu-k8s      Ready    control-plane   61d   v1.31.2
ubuntu-k8s-w1   Ready    <none>          61d   v1.31.2
ubuntu-k8s-w2   Ready    <none>          61d   v1.31.2
ryota@ubuntu-k8s:~$ kubectl get nodes -o wide
NAME            STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION     CONTAINER-RUNTIME
ubuntu-k8s      Ready    control-plane   61d   v1.31.2   10.128.2.2    <none>        Ubuntu 24.04.1 LTS   6.8.0-49-generic   cri-o://1.31.2
ubuntu-k8s-w1   Ready    <none>          61d   v1.31.2   10.128.2.3    <none>        Ubuntu 24.04.1 LTS   6.8.0-49-generic   cri-o://1.31.2
ubuntu-k8s-w2   Ready    <none>          61d   v1.31.2   10.128.2.4    <none>        Ubuntu 24.04.1 LTS   6.8.0-49-generic   cri-o://1.31.2
```

# 各リソース詳細情報の出力

`kubectl describe` を使う。

## podの詳細を確認

エラーがある場合はConditionsやEventsに表示される。

```jsx
ryota@ubuntu-k8s:~$ kubectl describe pod ryosuke-deployment-7dff6c7486-hk7h4
Name:             ryosuke-deployment-7dff6c7486-hk7h4
Namespace:        default
Priority:         0
Service Account:  default
Node:             ubuntu-k8s-w1/10.128.2.3
Start Time:       Fri, 15 Nov 2024 09:40:21 +0000
Labels:           app=ryosuke-deployment
                  pod-template-hash=7dff6c7486
Annotations:      <none>
Status:           Running
IP:               10.244.1.53
IPs:
  IP:           10.244.1.53
Controlled By:  ReplicaSet/ryosuke-deployment-7dff6c7486
Containers:
  nginx:
    Container ID:   cri-o://3cedef57de7cd6b69b6066bc99e10d33a14ce676d7b30a1e9abc9d1fc890702f
    Image:          nginx
    Image ID:       docker.io/library/nginx@sha256:0c86dddac19f2ce4fd716ac58c0fd87bf69bfd4edabfd6971fb885bafd12a00b
    Port:           80/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Mon, 02 Dec 2024 01:21:29 +0000
    Ready:          True
    Restart Count:  3
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-twxb4 (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  kube-api-access-twxb4:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:                      <none>
```

## Serviceの詳細表示

```jsx
ryota@ubuntu-k8s:~$ kubectl describe deployments.apps ryosuke-deployment
Name:                   ryosuke-deployment
Namespace:              default
CreationTimestamp:      Fri, 15 Nov 2024 09:40:20 +0000
Labels:                 app=ryosuke-deployment
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=ryosuke-deployment
Replicas:               2 desired | 2 updated | 2 total | 2 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=ryosuke-deployment
  Containers:
   nginx:
    Image:         nginx
    Port:          80/TCP
    Host Port:     0/TCP
    Environment:   <none>
    Mounts:        <none>
  Volumes:         <none>
  Node-Selectors:  <none>
  Tolerations:     <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Progressing    True    NewReplicaSetAvailable
  Available      True    MinimumReplicasAvailable
OldReplicaSets:  <none>
NewReplicaSet:   ryosuke-deployment-7dff6c7486 (2/2 replicas created)
Events:          <none>
```

## Pod自体が出したログの確認

`kubectl logs` を使う。PodがRunningでなければならない。

```jsx
ryota@ubuntu-k8s:~$ kubectl logs ryosuke-deployment-7dff6c7486-hk7h4
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2024/12/02 01:21:30 [notice] 1#1: using the "epoll" event method
2024/12/02 01:21:30 [notice] 1#1: nginx/1.27.3
2024/12/02 01:21:30 [notice] 1#1: built by gcc 12.2.0 (Debian 12.2.0-14)
2024/12/02 01:21:30 [notice] 1#1: OS: Linux 6.8.0-49-generic
2024/12/02 01:21:30 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2024/12/02 01:21:30 [notice] 1#1: start worker processes
2024/12/02 01:21:30 [notice] 1#1: start worker process 24
2024/12/02 01:21:30 [notice] 1#1: start worker process 25
2024/12/02 01:21:30 [notice] 1#1: start worker process 26
2024/12/02 01:21:30 [notice] 1#1: start worker process 27
```