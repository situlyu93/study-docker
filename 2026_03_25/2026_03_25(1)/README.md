## RedmineコンテナとDB用コンテナ を作ってみよう

### Redmineとは
- 誰が何をするかを示したToDoを管理するソフトウェアで、backlogと同じ使い方 / 用途で使われる

### try!

- RedmineとDBコンテナを繋ぐネットワークを作成する
```bash
> docker desktop start
> docker network create redmine000net1
> docker network ls
NETWORK ID     NAME             DRIVER    SCOPE
4ac274f7bdfd   redmine000net1   bridge    local
```

- MySQLコンテナの作成 / 起動
```bash
docker run --name mysql000ex1 -dit --net=redmine000net1 -e MYSQL_ROOT_PASSWORD=myrootpass -e MYSQL_DATABASE=redmine000db -e MYSQL_USER=redmine000kun -e MYSQL_PASSWORD=rkunpass mysql:8.0 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --default-authentication-plugin=mysql_native_password
docker ps

```

- Redmineコンテナの作成 / 起動
```bash
docker run -dit --name redmine000ex14 --network redmine000net1 -p 8086:3000 -e REDMINE_DB_MYSQL=mysql000ex1 -e REDMINE_DB_DATABASE=redmine000db -e REDMINE_DB_USERNAME=redmine000kun -e REDMINE_DB_PASSWORD=rkunpass redmine
```

- REDMINE_DB_PORT というのがあるらしい。
  - この変数を使用すると、カスタムのデータベース接続ポートを指定できます。指定しない場合は、デフォルトで通常の接続ポート(mysqlの場合は3306)
  - これはredmineコンテナとmysqlコンテナの二つを繋ぐnetworkのポートという事？？ <- 調べる


- コンテナが正しく起動しているか確認
```bash 
> docker ps
  CONTAINER ID   IMAGE       COMMAND                   CREATED          STATUS          PORTS                                         NAMES
  73457a1f0032   redmine     "/docker-entrypoint.…"   14 seconds ago   Up 11 seconds   0.0.0.0:8086->3000/tcp, [::]:8086->3000/tcp   redmine000ex14
  8e6475bc0986   mysql:8.0   "docker-entrypoint.s…"   53 seconds ago   Up 52 seconds   3306/tcp, 33060/tcp                           mysql000ex1

- localhost 8086にアクセス

- 試しに運用してみる

- 右上の「登録する」ボタンから新規ユーザの登録
- 登録したユーザで、ログインしようとすると「承認待ちです」とでるため、adminでログイン
  - 両方「admin」で入れる
- 登録した新規ユーザがなかったので、adminで新しいユーザをcreate

- コンテナが所有しているdbに入り、作ったuserがあるか確認しよう！
```bash
docker exec -it mysql000ex1 mysql -u root -p redmine000db
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| redmine000db       |
| sys                |
+--------------------+
mysql> use redmine000db
mysql> show tables;
+---------------------------+
| Tables_in_redmine000db    |
 ....
| users                     |
+---------------------------+
mysql>   DESCRIBE users; 　// 
+-------------------------+--------------+------+-----+---------+----------------+
| Field                   | Type         | Null | Key | Default | Extra          |
+-------------------------+--------------+------+-----+---------+----------------+
| id                      | int          | NO   | PRI | NULL    | auto_increment |
| login                   | varchar(255) | NO   |     |         |                |
| hashed_password         | varchar(40)  | NO   |     |         |                |
| firstname               | varchar(30)  | NO   |     |         |                |
| lastname                | varchar(255) | NO   |     |         |                |
| admin                   | tinyint(1)   | NO   |     | 0       |                |
| status                  | int          | NO   |     | 1       |                |
| last_login_on           | datetime     | YES  |     | NULL    |                |
| language                | varchar(5)   | YES  |     |         |                |
| auth_source_id          | int          | YES  | MUL | NULL    |                |
| created_on              | timestamp    | YES  |     | NULL    |                |
| updated_on              | timestamp    | YES  |     | NULL    |                |
| type                    | varchar(255) | YES  | MUL | NULL    |                |
| mail_notification       | varchar(255) | NO   |     |         |                |
| salt                    | varchar(64)  | YES  |     | NULL    |                |
| must_change_passwd      | tinyint(1)   | NO   |     | 0       |                |
| passwd_changed_on       | datetime     | YES  |     | NULL    |                |
| twofa_scheme            | varchar(255) | YES  |     | NULL    |                |
| twofa_totp_key          | varchar(255) | YES  |     | NULL    |                |
| twofa_totp_last_used_at | int          | YES  |     | NULL    |                |
| twofa_required          | tinyint(1)   | YES  |     | 0       |                |
+-------------------------+--------------+------+-----+---------+----------------+
21 rows in set (0.00 sec)

mysql> SELECT COUNT(*) FROM users;
+----------+
| COUNT(*) |
+----------+
|        6 | // ???
+----------+
1 row in set (0.00 sec)
// こんなのがいるらしい↓
mysql> select firstname , lastname from users;
+-----------+------------------+
| firstname | lastname         |
+-----------+------------------+
| Redmine   | Admin            |
|           | Anonymous users  |
|           | Non member users |
|           | Anonymous        |
| test      | saito            |
| test      | test             |
+-----------+------------------+
6 rows in set (0.00 sec)
exit
```
### REDMINE_DB_PORT についてみてみる　<- 表記されないので断念。
```bash
docker exec -it redmine000ex14 env
docker exec -it redmine000ex14 printenv REDMINE_DB_PORT
// 上記二つで何も出ない
```