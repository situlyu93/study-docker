## 2026/03/24
docker image を削除する

今までは `docker rm <コンテナ名>`でコンテナの削除をしていたが、image はたまり続けてしまう。
従って不要になったdocke image を削除する
  - 補足：削除したい image から立ち上がっているdocke コンテナがある場合、その imageは削除できないため必ずコンテナを止める必要がある！

## 今回使うコマンド
- `docker image ls`
  - イメージ一覧を取得するコマンド

- `docker image rm <image_name>`
  - image_name のイメージを削除する

## 復習を兼ねてメモ
- windows で docker を動かすにはまず **docker engine**を立ち上げる必要がある
  - `docker desktop start`
- 確認後、wsl 環境にて起動しているか確認
  - `wsl -l -v`
```bash
> docker desktop start
  ✓ Starting Docker Desktop
> wsl -l -v
    NAME              STATE           VERSION
    docker-desktop    Running         2
```

- 削除したいイメージをもとに立ち上がっているコンテナがあった場合、停止させる必要があるため、コンテナが起動していないかを確認
  - `docker ps -a`
```bash
> docker ps -a
  CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

- docker image の一覧を表示
  - `docker image ls`
```bash
> docker image ls
  IMAGE            ID             DISK USAGE   CONTENT SIZE   EXTRA
  httpd:latest     331548c5249b        177MB         47.6MB
  nginx:latest     dec7a90bd097        240MB         65.8MB
```

- この二つを消してみる
  - `docker image rm httpd:latest nginx:latest`
```bash
> docker image rm httpd:latest nginx:latest
  Untagged: httpd:latest
  Deleted: sha256:331548c5249bdeced0f048bc2fb8c6b6427d2ec6508bed9c1fec6c57d0b27a60
  Untagged: nginx:latest
  Deleted: sha256:dec7a90bd0973b076832dc56933fe876bc014929e14b4ec49923951405370112
```

