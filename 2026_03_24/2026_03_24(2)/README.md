## 2026/03/24
**WordPressの構築**

### WordPressを構築する理由
- WordPress は「WordPress + Apache + PHPの実行環境」が含まれたコンテナと、「MySQL」のコンテナを2つ立てる必要がある
- フロントからDBにリクエストを送ったり、フロントからデータを書き換えたり、DBからデータを取り出したり...など、サイト側とDB側が繋がっている必要がある。

- 2つのコンテナを**ネットワーク**で接続することが目的！！

### 起動するコンテナについて
- 今回は練習用として以下のコンテナ構成で起動してみる
- DBは責務が違うため、コンテナを分離する
```
- wordpress:apache
  - WordPress本体 + PHP + Apache が入ったコンテナ
- mysql または mariadb
  - DB サーバー用コンテナ
```
- しかしより分離した構成もある(下記は本番環境寄りの構成)
- 細かく見ると、`Apache`と`PHP`の責務は別
  - nginx や Apache は HTTP を受けて、静的ファイル配信やリバースプロキシを担当します。
  - PHP-FPM は PHP コードを実行する担当です。
```
- nginx or apache
- wordpress:fpm
- mysql
```

## 二つのコンテナをネットワークで繋ぐために、仮想ネットワークを作成/削除する New Command!!
- 仮想ネットワークを作成するコマンド。このネットワーク名を使って、二つのコンテナを繋ぐ
  - `docker network create <ネットワーク名>`
- 仮想ネットワークを削除するコマンド。
  - `docker network rm <ネットワーク名>`


## 今回使うコマンド
- MySQLのコンテナを作成するために使用するコマンド
```
docker run --name <コンテナ名> -dit --net=<ネットワーク名> -e MYSQL_ROOT_PASSWORD=<MySQLのrootユーザのパスワード> -e MYSQL_DATABASE=<データベース名> -e MYSQL_USER=<MySQLのユーザ名> -e MYSQL_PASSWORD=<MySQLのパスワード> mysql --character-set-server=<文字コード> --collation-server=<照合順序> --default-authentication-plugin=<認証情報>
```
- `-dit` : 裏で起動してから後から入るコマンド
  - -d : バックグラウンドで起動する(コンテナを起動した際、ターミナルに戻る)
  - -i : 標準入力を開いたままにする(コンテナに対してキーボード入力を送れるように)
  - -t : 議事端末を割り当てる(ターミナルっぽい表示を使えるようにする)
    - -it : 使うこと多い。コンテナの中で作業する(sql分を打つ)時などによく使う

- `--net` or `--network`
  - コンテナが接続するネットワークを決める

- `MYSQL_ROOT_PASSWORD`
  - rootユーザは使わないのが基本！
    - 全ての権限が割り当てられているため、誤ったコマンドを実行し、環境を壊す可能性があるから。

- `MYSQL_DATABASE`
  - データベース名の指定

- `MYSQL_USER`
  - rootユーザではないユーザの作成
  - 本来だと、書き込み権限などを明確に指定することのほうが多い

- `MYSQL_PASSWORD`
  - rootユーザではないユーザのパスワード指定


- WordPressのコンテナを作成するために使用するコマンド
```
docker run --name <コンテナ名> -dit --net=<ネットワーク名> -p <ポート設定> -e WORDPRESS_DB_HOST=<データベースのコンテナ名> -e WORDPRESS_DB_NAME=<データベース名> -e WORDPRESS_DB_USER=<データベースのユーザ名> -e WORDPRESS_DB_PASSWORD=<データベースのパスワード> wordpress
```

## 実行！
- 二つのコンテナを繋ぐネットワークを作成する
```bash
> docker network create wordpress000net1
  754bd3faffccf411e06cbc4d306e0627ba70163a56f14ba4ea165097530ce030
> docker network ls
  754bd3faffcc   wordpress000net1   bridge    local
```

- run コマンドを実行してMySQLコンテナを立てる
```bash
> docker run --name mysql000ex11 -dit --net=wordpress000net1 -e MYSQL_ROOT_PASSWORD=myrootpass -e MYSQL_DATABASE=wordpress000db -e MYSQL_USER=wordpress000kun -e MYSQL_PASSWORD=wkunpass mysql:8.0 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --default-authentication-plugin=mysql_native_password
> docker ps
  CONTAINER ID   IMAGE       COMMAND                   CREATED         STATUS         PORTS                 NAMES
  1744e8ff41fb   mysql:8.0   "docker-entrypoint.s…"   9 seconds ago   Up 3 seconds   3306/tcp, 33060/tcp   mysql000ex11
```

- run コマンドを実行してWordPressコンテナを立てる
```bash
> docker run --name wordpress000ex12 -dit --net=wordpress000net1 -p 8085:80 -e WORDPRESS_DB_HOST=mysql000ex11 -e WORDPRESS_DB_NAME=wordpress000db -e WORDPRESS_DB_USER=wordpress000kun -e WORDPRESS_DB_PASSWORD=wkunpass wordpress
```

- localhost 8085 にアクセス！
  - wordpress画面が描画されていればOK！

- コンテナの停止
```bash
> docker stop wordpress000ex12
> docker stop mysql000ex11
> docker ps -a
  CONTAINER ID   IMAGE       COMMAND                   CREATED         STATUS                       PORTS     NAMES
  f794c986155c   wordpress   "docker-entrypoint.s…"   4 minutes ago   Exited (137) 7 seconds ago             wordpress000ex12
  1744e8ff41fb   mysql:8.0   "docker-entrypoint.s…"   9 minutes ago   Exited (0) 2 seconds ago               mysql000ex11
```

- コンテナの削除
```bash
> docker rm wordpress000ex12
> docker rm mysql000ex11
> docker ps -a
  CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

- イメージの削除
```bash
> docker image rm wordpress
> docker image rm mysql:8.0
> docker image ls
```

- ネットワークの削除
```bash
> docker network rm wordpress000net1
> docker network ls
```

## メモ
### なぜMySQLコンテナを先に立てる必要があるのか
- WordPressコンテナが先に立ち上がっても、接続先の MySQL が起動していないと、DB接続に失敗するから。
  - WordPress側から見たら、「WORDPRESS_DB_HOST」や「WORDPRESS_DB_NAME」ってなに？？ってなる！

### WordPressの環境変数「WORDPRESS_DB_NAME」などの環境変数は自由なものでいいのか
- Wordpress側が「この値(WORDPRESS_DB_NAME)を設定してね」と決めているため、一言一句間違えてはいけない
  - https://hub.docker.com/_/wordpress#:~:text=The%20following%20environment%20variables%20are%20also%20honored%20for%20configuring%20your%20WordPress%20instance