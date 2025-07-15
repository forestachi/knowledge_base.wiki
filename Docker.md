# Docker Toolbox
- Docker ToolboxのDocker Quickstart Terminalでコピペ
  - 左上のアイコンクリックから編集→範囲指定→右クリック
  - insertでpaste

- proxy settings of docker toolbox(on windows)
  - 環境変数HTTP_PROXY, HTTPS_PROXYを設定する
  - Docker Quickstart Terminalを起動
  - docker-machine rm -f default
  - docker-machine create --driver "virtualbox" --virtualbox-memory "3072" --engine-env HTTPS_PROXY=http://xxx.co.jp:8080 default
  - ref https://qiita.com/ryotaro76/items/3c6bc3f76fafb9f7e0fb

# docker-compose
- docker-composeでエラー
  - sudoする or ユーザーをdockerグループに入れる
    - sudo groupadd docker
    - sudo gpasswd -a $USER docker
    - sudo systemctl start docker
```
ERROR: Couldn't connect to Docker daemon at http+docker://localhost - is it running?
```

- docker-compose buildでエラー
  - 新しいバージョンのdockerとdocker-composeを入れる
```
ERROR: Version in "./docker-compose.yml" is unsupported.
```
- docker compose buildでエラー その2
  - `failed to solve: process "/bin/sh -c yum update -y &&     yum clean all" did not complete successfully: exit code: 139`
  - 139で落ちるのは古いOSでvsyscallを使っている＆それが無効になっているせい？
    - https://qiita.com/nakat-t/items/271071eeb0c0c9143396

# etc

- containerのvolumesの設定を見る
```Shell
docker inspect container-name
```

- コンテナを起動したままにするために「tailf /dev/null」を使うことがある

- laradockのmssqlは~/laradock/dataにデータが保存され、mssql/setup.shに書いた処理(create tableとか)をやってくれるみたい。

- mock server on docker
  - prismというものが良いらしい？
    - https://qiita.com/itouuuuuuuuu/items/f5f6dd31b9e9038e08af
  - 同様のソフトは他にもあるので要検証
