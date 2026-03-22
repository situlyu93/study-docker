## 2026/03/22
**nginx**(エンジンエックス)のコンテナを作成する

## nginxとは
- Apacheと同じく、Webサーバ機能を提供するソフトウェア。
- Apacheのイメージ名は「httpd」だったが、nginxのイメージ名は**「nginx」**である

## 今回使うコマンド
- `docker run --name nginx000ex1 -d -p 8080:80 nginx`
  - nginxのimageがローカルにあるか調べる
  - ある場合：コンテナを立てる
  - ない場合：imageをdocker hubからダウンロード(pull)してきて、コンテナを立てる

---
- 初めて`nginx`のイメージをダウンロードする かつ nginxを起動するコマンド
  - nginxというimageがあるかないか、調べる ↓
    ```bash
    > docker iamge ls
      IMAGE            ID             DISK USAGE   CONTENT SIZE   EXTRA
      httpd:latest     331548c5249b        177MB         47.6MB
      node:22-alpine   8094c002d082        231MB         57.6MB
    ```
  - ないため、`docker run`を実行した際には、イメージをダウンロードしてくることが確認できた

```bash 
> docker run --name nginx000ex1 -d -p 8080:80 nginx
  Unable to find image 'nginx:latest' locally
  9baba07a35b6: Pull complete
  f0b77348d9b0: Pull complete
  ...
```
- `ps`コマンドで、コンテナが起動した確認
```bash
> docker ps
  CONTAINER ID   IMAGE     COMMAND                   CREATED          STATUS          PORTS                                     NAMES
  61b5609ea1a8   nginx     "/docker-entrypoint.…"   26 seconds ago   Up 26 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   nginx000ex
```

- localhost 8000 にアクセス
  - Welcome to nginx! が表示されれば成功！

- コンテナの停止
```bash
> nginx000ex1
> docker ps
  CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
> docker ps -a
  CONTAINER ID   IMAGE     COMMAND                   CREATED         STATUS                        PORTS     NAMES
  61b5609ea1a8   nginx     "/docker-entrypoint.…"   2 minutes ago   Exited (137) 35 seconds ago             nginx000ex1
```

- コンテナの削除
```bash
> docker rm nginx000ex1
> docker ps -a
  CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

