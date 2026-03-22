## 2026/03/22
**Apache **用のコンテナにアクセスする。

## Apache  について簡単に
- Apache とは、Webサーバ機能を提供するソフトウェアである
- 従って、Apache が動いているサーバに**ファイルを置けば**、webサイトとして見れるようになる。

## コンテナと通信するには
- 以前のコマンド `docker run  --name apa000ex1 -d httpd` で作成したコンテナは **コンテナ外からアクセスできない状態** になっている
  - httpd imageで作成したコンテナは自動的に「ポート80」を待機中にしているが、コンテナ自体は外と接続することはできない
  - 従って、ホスト側(Physical Host側)にアクセスし、コンテナと繋げてもらう必要がある。
  - ホスト側のポートをコンテナと繋ぐ必要があり、上記のコマンドの中に指定しなければならない。
                                               +--------------------------+
                                               |     Apache Container     |
                                               |      listening :80       |
                                               +--------------------------+
                                               |      Docker Engine       |
                                               +--------------------------+
                                               |          Linux           |
+--------------------+                         +--------------------------+
|      User PC       | ----------------------> |   Physical Host / PC     |
|  Browser           |                         |       Windows 11         |
|  http://localhost  |                         |                          |
|      :8080         |                         +--------------------------+
+--------------------+
flowchart LR
    PC["ユーザのPC<br/>ブラウザ<br/>localhost:8080"]

    A["Apacheコンテナ<br/>80番ポート待機中"]
    B["Docker Engine"]
    C["Linux"]
    D["物理ホスト / Windows 11"]

    A --> B --> C --> D

    PC -. "localhost:8080 にアクセス" .-> D
    D -. "× -p 8080:80 が無いため届かない" .-> A

## 今回使うコマンド
- `docker run  --name apa000ex1 -d -p 8080:80 httpd`
  - ホスト側のポート番号 : コンテナのポート番号


---

- Apacheイメージからコンテナを作成する時にポート設定を行う
```bash
> docker run  --name apa000ex1 -d -p 8080:80 httpd
  097bb2118571057fd1d21cd8576248b5782db3f948d4d1bffb5a1ea876355a72
> docker ps
  CONTAINER ID   IMAGE     COMMAND              CREATED              STATUS              PORTS                                     NAMES
  097bb2118571   httpd     "httpd-foreground"   About a minute ago   Up About a minute   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   apa000ex1
```
- localhost:8080/ にアクセスする
  - It works! が表示されていれば成功!!

- 

