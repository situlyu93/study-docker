## コンテナのイメージ化をしてみよう！

- コンテナからイメージを作る！
- 既存のコンテナからイメージを作ることで、今まで行ってきた`index.html`をコピーし、反映させる必要がなくなり、最初から`index.html`の中身が反映された状態でコンテナを起動できる

### コンテナのイメージ化方法は２つ
- commitでイメージを作る
- Dockerfileでイメージを作る


## try! : commitでコンテナのイメージ化を行う
- apacheコンテナを作成する
```bash
docker run --name apa000ex1 -d -p 8080:80 httpd
```

- コンテナをイメージに書き出す
```bash
> docker commit apa000ex1 ex1_original

```

- imageが作成できたかを確認
```bash
> docker image ls
  IMAGE                 ID             DISK USAGE   CONTENT SIZE   EXTRA
  ex1_original:latest   47a39fdf701e        175MB         45.2MB
  httpd:latest          331548c5249b        177MB         47.6MB    U (このimageを使ったコンテナがあるから消せないよのサイン。消したい場合はコンテナを停止するのではなく削除する必要がある)
```

  - これで今度から、このイメージを使って起動することができる
  - 新しくコンテナでpackageを`npm install`した時などにメリットがある
    - このコンテナからimageを作ることで、毎回`npm install`が走ることが無くなる！！！
    - このimageから作らないコンテナを毎回起動した場合、手動でインストールを毎回走らせる必要がある


---
## try : Dockerfileでコンテナのイメージ化を行う

- Dockerfileを作成する
  - .txtとしてもいいが、vscodeで開いている場合は直接編集できる
**中身**
```Dockerfile
FROM httpd
COPY ./index.html /usr/local/apache2/htdocs/
```
**意味**
FROM : もとにするイメージを指定する
COPY : 「コピー元path コピー先path」 で記載する
  - コピー元pathは`build`する際に絶対パスで指定するため、Dockerfile内に書くpathは相対パスでよい

- buildコマンドの実行
- `docker-mount`内に、dockerfileが含まれている必要があり、そのdockerfileを見てイメージを作成する
```bash
docker build -t ex1_original C:\Users\abc11\Documents\My-Study\study-docker\docker-mount
```
- imageの確認
```bash
> docker image ls
IMAGE                 ID             DISK USAGE   CONTENT SIZE   EXTRA
  ex1_original:latest   aea3f2b01a95        175MB         45.2MB
```

- コンテナを起動してみる
  - index.htmlに書いてある `hello docker`が最初から描画されれば成功
```bash
docker run --name dockerBuild -d -p 8080:80 ex1_original
```
![alt text](image.png)

