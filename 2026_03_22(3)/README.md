## 2026/03/22
**Apache **用のコンテナを複数立てる！！

## 今回使うコマンド
- `docker run  --name apa000ex1 -d -p 8081:80 httpd`
- `docker run  --name apa000ex2 -d -p 8082:80 httpd`
- `docker run  --name apa000ex3 -d -p 8083:80 httpd`

---
- コンテナを3つ立ててみる
```bash
> docker run  --name apa000ex1 -d -p 8081:80 httpd
  fef572295e72e92759338482e9ed68e95f7f5e630bbd99f5728d96d349276012
> docker run  --name apa000ex2 -d -p 8082:80 httpd
  e1b8839d5330a8fb0c53bc607d6355da9f441c37ce9b05ab72a538cad949a8e7
> docker run  --name apa000ex3 -d -p 8083:80 httpd
  818f00f07c5a2165d75e57335ea9eb484e012b18c25ea143636c13b11e396a79
```
```bash
> docker ps
  CONTAINER ID   IMAGE     COMMAND              CREATED              STATUS              PORTS                                     NAMES
  818f00f07c5a   httpd     "httpd-foreground"   18 seconds ago       Up 17 seconds       0.0.0.0:8083->80/tcp, [::]:8083->80/tcp   apa000ex3
  e1b8839d5330   httpd     "httpd-foreground"   55 seconds ago       Up 55 seconds       0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   apa000ex2
  fef572295e72   httpd     "httpd-foreground"   About a minute ago   Up About a minute   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   apa000ex1
```

- localhost:8081 , 8082 , 8083 にアクセスする
  - 全てでIt works!が表示されれば成功

