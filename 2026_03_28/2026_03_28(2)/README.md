## ボリュームマウントを実践しよう

### ボリュームマウントとは
- バインドマウントとは違い、docker engine上にマウントすること
- メリットは「バインドマウントとは違い簡単に触れない事！！」
- デメリットは少しややこしいこと！

### try!!!

- マウントするボリュームを作成する
- 先ほど見たくコマンド一回で作成できるわけではなく、docker engine上にマウントするためボリュームを作成しておく必要がある
```bash
docker volume create apa000vol1
```
- 補足 : `docker volume ls` で実行できる

- apacheコンテナを作成する
```bash
docker run --name apa000ex1 -d -p 8080:80 -v apa000vol1:/usr/local/apache2/htdocs httpd
```

- ボリュームの詳細情報を確認しよう
```bash
> docker volume inspect apa000vol1
  [
    {
        "CreatedAt": "2026-03-27T23:31:10Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/apa000vol1/_data",
        "Name": "apa000vol1",
        "Options": null,
        "Scope": "local"
    }
]
```

- マウントされているか否かを確認しよう
```bash
> docker container inspect apa000ex1
          "Mounts": [
            {
                "Type": "volume",
                "Name": "apa000vol1",
                "Source": "/var/lib/docker/volumes/apa000vol1/_data",
                "Destination": "/usr/local/apache2/htdocs",
```

- docker engineに`docker-mount/index.html`をコピーし、同じように描画させてみよう！！
```bash
docker cp C:\Users\abc11\Documents\My-Study\study-docker\docker-mount\index.html apa000ex1:/usr/local/apache2/htdocs/index.html
```

- なぜ `apa000vol1`ではなく、`apa000ex1`を指定しなければいけないのか
  - バインドマウントでは、直接`docker-mount/index.html`をいれた。
  - それであれば`apa000vol1:/usr/local/apache2/htdocs/index.html`でいいのでは？？
  - 前回打ったコマンドはこれ
   ```bash
   -v  C:\Users\abc11\Documents\My-Study\study-docker\docker-mount:/usr/local/apache2/htdocs httpd
   ```
  - この場合、ホスト側の`docker-mount`内をごちゃごちゃいじることで、変更が反映されていた
  - 上記に倣った場合、ボリューム(`apa000vol1`)に直接入れればいいのでは？となるが、できないらしい。
  - ただし、`apa000ex1:/user...`のように入れた場合でも反映されると覚える。(コンテナ内のディレクトリを変更してもボリュームマウントでは動く。docker engineがよしなに上手くやっているぽそう)

**メモ**
- コンテナ内(`apa000ex1`)には`/usr/local/apache2/htdocs/index.html`というディレクトリはある。volume内にはない。
- `docker cp`コマンドは**ローカル⇔コンテナ**には対応しているが、**ローカル⇔volume**には対応していない