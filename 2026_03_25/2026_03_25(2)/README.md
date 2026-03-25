## RedmineコンテナとDB用コンテナを作ってみよう ver2
- 前回はMySQLだったが今回は、MariaDBを使うよ

### try!!

- redmineとDBコンテナを繋ぐネットワークを作成する
```bash
> docker desktop start
> docker network create redmine000net1
> docker network ls
```

- MariaDBのコンテナを作成する
```bash
docker run --name mariadb000ex1 -dit --net=redmine000net1 -e MYSQL_ROOT_PASSWORD=mariarootpass -e MYSQL_DATABASE=redmine000db -e MYSQL_USER=redmine000kun -e MYSQL_PASSWORD=rkunpass mariadb --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --default-authentication-plugin=mysql_native_password
```

- redmineコンテナを作成
```bash
docker run -dit --name redmine000ex1 --network redmine000net1 -p 8080:3000 -e REDMINE_DB_MYSQL=mariadb000ex1 -e REDMINE_DB_DATABASE=redmine000db -e REDMINE_DB_USERNAME=redmine000kun -e REDMINE_DB_PASSWORD=rkunpass redmine
```