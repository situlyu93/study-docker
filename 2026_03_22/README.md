## 2026/03/22
**apache**用のコンテナを作成 + 起動 + 削除する ↓

### 使用するコマンド
- `docker run  --name apa000ex1 -d httpd`
  - --name apa000ex1 : apa000ex1 という名前のコンテナを作成する
  - -d : バックグラウンドで実行する(実務でよく使っているのは`-i`(対話モード))
  - httpd : Apache のイメージ名。バージョン指定していないので最新版(latest)が使用される

- `docker ps`
  - 稼働しているコンテナを一覧で表示してくれるコマンド

- `docker stop <コンテナ名>`
  - 動いているコンテナを停止するコマンド
  - docker enguinが停止するわけではなく、あくまで**コンテナの停止**

- `docker ps -a`
  - `docker ps`とは違い、「動いていないコンテナ」も含めて全表示してくれるコマンド
  - コンテナを停止させたときのみ、動いていないコンテナとして記載され、`rm`などで消したときは消されているため表示されない

- `docker rm <コンテナ名>`
  - 指定したコンテナ名を削除するコマンド。
    - コンテナ名が停止状態(Exited)でない限り、このコマンドは通らないため `docker rm -f <コンテナ名>`をするか、上記の `stop` コマンドで停止させる

---
- Apache イメージをpullし、apa000ex1コンテナを起動しよう

```bash
> docker run  --name apa000ex1 -d httpd
  // エラー↓
  failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine; check if the path is correct and if the daemon is running: open //./pipe/ dockerDesktopLinuxEngine: The system cannot find the file specified.
```
- 理由：docker enguin が起動していないから。
```bash
> wsl -l -v
  NAME              STATE           VERSION
  docker-desktop    Stopped         2
```

- 解決：`docker desktop start` or docker desktop アプリを開くと自動的に起動
```bash
> wsl -l -v
  NAME              STATE           VERSION
  docker-desktop    Running         2
> docker run  --name apa000ex1 -d httpd
  Unable to find image 'httpd:latest' locally
```

- 正しく「Apache コンテナ(httpdコンテナ)が起動できているか確認！！(STATUS = up で起動)
```bash
> docker ps
  CONTAINER ID   IMAGE     COMMAND              CREATED          STATUS          PORTS     NAMES
  e134d6fcd06f   httpd     "httpd-foreground"   52 seconds ago   Up 51 seconds   80/tcp    apa000ex1
```

- apa000ex1 コンテナを停止させる
```bash
> docker stop apa000ex1
> docker ps 
  CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

- apa000ex1 が停止しているが、削除されていないことを確かめる(STATUS = Exited で停止)
```bash
> docker ps -a
  CONTAINER ID   IMAGE     COMMAND              CREATED         STATUS                       PORTS     NAMES
  e134d6fcd06f   httpd     "httpd-foreground"   8 minutes ago   Exited (137) 3 minutes ago             apa000ex1
```

- apa000ex1 を削除する
```bash
> docker rm apa000ex1
> docker ps -a
  CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```