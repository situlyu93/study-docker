## docker compose を作成しよう

### docker composeとは
- 今まで手動で入力していた`docker run`コマンドや `docker stop`コマンドをdocker composeファイルが担ってくれるもの！
  - イメージとしてはスクリプトファイルに近い。docker composeに命令を送ったときdocker composeの中身が実行される！！

### docker composeとDockerfileの違い
- docker compose : いわゆる`docker run`コマンドの集合体(複数コンテナを一括で起動できる)で、作成するのはコンテナと周辺環境(ネットワークやボリューム)
- Dockerfile : コンテナからイメージを作るもの(リバースエンジニアリングに近い)なので、ネットワークやボリュームは作成できない

### docker composeファイルの例を見てみよう！！
- docker composeファイルは定義ファイルの通りに実行するだけなので、定義ファイルがないと実行されない
- そこで作成する必要があるのは**docker-compose.yml**
- 簡単な例をメモに書きながら整理してみる！！

```yaml
version:"3"

services:
  apa000ex2:
    image:httpd
    ports:
      - 8080:80
    restart:alway
```
- 上記は下記コマンドを実行したものと同じ
```bash
docker run --name apa000ex2 -d -p 8080:80 httpd
```

- 次の例ではWordPressコンテナを作成したときと同じ中身を記載してみる。
  - 今回はMySQLは書かないが、実際には書く必要がありcompose内に記載してあることで**2つのコンテナをまとめて！！**起動できる

```yaml
version:"3"

services:
  wordpress000ex1:
    depends_on: # 起動順序の指定。mysqlを先に立ち上げたことを思い出そう!!
      - mysql000ex1
    image:wordpress
    networks:
      - wordpress000net11
    ports:
      - 8085:80
    restart: always
    enviroment:
      WORDPRESS_DB_HOST=mysql000ex11
      WORDPRESS_DB_NAME=wordpress000db
      WORDPRESS_DB_USER=wordpress000kun
      WORDPRESS_DB_PASSWORD=wkunpass wordpress
  
  mysql000ex1:
    image:mysql:8.0
  networks:
    - wordpress000net1
  volumes:
    - ./my.cnf:/etc/mysql/conf.d/my.cnf
  restart: always
  enviroment:
    MYSQL_ROOT_PASSWORD=myrootpass
    MYSQL_DATABASE=wordpress000db
    MYSQL_USER=wordpress000kun
    MYSQL_PASSWORD=wkunpass
```

- これは下記コマンドを実行したのと同じ
```bash
docker run --name wordpress000ex1 -dit --net=wordpress000net1 -p 8085:80 -e WORDPRESS_DB_HOST=mysql000ex11 -e WORDPRESS_DB_NAME=wordpress000db -e WORDPRESS_DB_USER=wordpress000kun -e WORDPRESS_DB_PASSWORD=wkunpass wordpress
```

```bash
docker run --name mysql000ex11 -dit --net=wordpress000net1 -e MYSQL_ROOT_PASSWORD=myrootpass -e MYSQL_DATABASE=wordpress000db -e MYSQL_USER=wordpress000kun -e MYSQL_PASSWORD=wkunpass mysql:8.0 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --default-authentication-plugin=mysql_native_password
```

`servies` : コンテナの集合体のこと。今回のサービス群は「wordpress , mysql」になる
`restart` : 再起動ポリシーを指定できる。
  `always` : コンテナが停止すると常に再起動します。手動でコンテナを停止すると、Docker デーモンを再起動するか、コンテナを手動で再起動するまで再起動ポリシーを無視します

---
## try!!!
- 先ほどの例のように(少し違う)`docker-compose.yml`を作成しよう。

- `docker-compose up`で実行する！！
```bash
cd 'study-docker\2026_03_29\2026_03_29(1)'
docker desktop start
docker compose up
```

- localhost80805 にアクセスしてみる
![alt text](image.png)

- `docker compose down`でコンテナの停止 + 削除
```bash
docker compose down
docker ps -a
  CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

**大事なこと**
- image + volumeは削除されないため、手動で削除する必要がある
```bash
docker image ls
IMAGE              ID             DISK USAGE   CONTENT SIZE   EXTRA
mysql:5.7          4bc6bc963e6d        700MB          149MB
node:22-alpine     8094c002d082        231MB         57.6MB
wordpress:latest   ee74dc0ebbe7       1.08GB          275MB

docker image ls
DRIVER    VOLUME NAME
local     2026_03_291_mysql000vol1
local     2026_03_291_wordpress000vol1
```

- まとめて消していく
```bash
docker image rm 4bc6bc963e6d ee74dc0ebbe7
docker volume rm 2026_03_291_mysql000vol1 2026_03_291_wordpress000vol1
