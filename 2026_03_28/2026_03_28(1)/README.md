## バインドマウントをしてみよう！！

### バインドマウントとは
Dockerをインストールしたパソコンのドキュメントやデスクトップなど、Docker Engineの管理していない場所の既に存在するディレクトリをコンテナにマウントします。

簡単に言うと、Docke Engine上のディレクトリではなく、ローカルPCのディレクトリを参照するようにする方法
  - ただし参照というと`symlink`と混同してしまう。

## symlink と マウント の違い
- symlinkのコマンド
```bash
mklink /D project-Link C:\data\project
```
上記のコマンドは「**現在いるディレクトリにproject-Linkというリンク付きのディレクトリを作成する。リンク先はC:\data\project**」という意味。
あくまで、project-Linkはリンク自体の機能しか持たず、本物の実態(\data\project)を指している

- マウントのコマンド
```
-v /host/app:/container/app
   ホスト側  :コンテナ側
```
**「コンテナ内の`/container/app`という場所に`/host/app`をそのまま載せるイメージ。
- 「/container/app」と「/host/app」が簡単に切り離せる -> 切り離せることによりコンテナを簡単に捨てることできる -> データは保持したままで！
というメリットを享受できる。
- 簡単に切り離せることが出できるため、USBメモリとPCを指したときと同じ「マウント」と言う！

---
### try!
- Apacheコンテナを起動する
```bash
> docker desktop start
> docker run --name apa000ex1 -d -p 8080:80 -v C:\Users\abc11\Documents\My-Study\study-docker\docker-mount:/usr/local/apache/htdocs httpd
> docker ps
```
- localhost 8080 にアクセス

**index.html**が反映されなかった

理由：Apatchコンテナ側の記憶領域(マウント先)が間違っていた
- `/usr/local/apache/htdocs httpd` ✘
- `/usr/local/apache2/htdocs httpd` ✓

- コンテナを作り直す
```bash
docker run --name apa000ex1 -d -p 8080:80 -v  C:\Users\abc11\Documents\My-Study\study-docker\docker-mount:/usr/local/apache2/htdocs httpd
```

- localhost8000にアクセス
- Apatchはディレクトリがあるが、空の時`indexof/`と表示されるため確認
- index.htmlを `docker-mount`に入れてみる -> 反映されることを確認 -> 確認された！！

**大事なこと**
- コンテナ内の記憶領域(`/usr/local/apache2/htdocs`)が**マウント先**
- 実際のフォルダ名 / ディレクトリ名が **マウント元**
- 今回の場合、USBメモリを挿すのがローカルPC側で、挿される側がコンテナ側？という認識でいいのか？？
