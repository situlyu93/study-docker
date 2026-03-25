# study-docker
dockerを勉強用に動かし、メモを取っておくリポジトリ。

# 環境
- windows 11 home
- wsl2 環境でdockerを動かす。

### 大事メモ
```bash 
> docker network ls
NETWORK ID     NAME             DRIVER    SCOPE
9a25ec5810dd   bridge           bridge    local
3ae6ad12c66d   host             host      local
7fe1c87f0629   none             null      local
```
上記で出る、ネットワークはdocker engineが使うものであるため消してはダメ。

