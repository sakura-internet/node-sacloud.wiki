## 目次
[インストール＆初期設定](#install)

[表示系コマンド](#show)
* [サーバの一覧を見る](#show-server)
* [サーバの詳細を見る](#show-server-id)
* [ディスクの一覧を見る](#show-disk)
* [ディスクの詳細情報を見る](#show-disk-id)

[サーバの作成手順](#create-server-tejun)
* [サーバを作る](#create-server)
* [ネットワークインターフェイスを作る](#create-interface)
* [ネットワークインターフェイスを接続する](#connect-interface)
* [ディスクを作る](#create-disk)
* [ディスク名とコネクションを変更する](#update-disk)
* [ディスクをサーバに接続する](#attach-disk)
* [ディスクにホスト名、パスワード、IPアドレス、SSHキーを書き込む](#modify-disk)
* [ディスクのデータを別のディスクにコピーする](#copy-disk)

[サーバ操作系コマンド](#ops)
* [サーバを起動する](#ops-start-server)
* [サーバを停止する](#ops-stop-server)
* [ISOイメージを挿入する](#insert-cdrom)
* [ISOイメージを排出する](#eject-cdrom)
* [タグを設定する](#set-tags)

[サーバの削除手順](#delete-server-tejun)
* [ネットワークインターフェイスを切断する](#disconnect-interface)
* [ネットワークインターフェイスを削除する](#delete-interface)
* [ディスクをサーバから切断する](#detach-disk)
* [ディスクを削除する](#delete-disk)
* [サーバを削除する](#delete-server)

[スイッチ関連コマンド](#switch)
* [スイッチの一覧を見る](#switch-list)
* [スイッチを作る](#create-switch)
* [スイッチを削除する] (#delete-switch)
* [ルータ＋スイッチの一覧を見る](#internet-list)
* [ルータ＋スイッチを作る](#create-internet)
* [ルータ＋スイッチを削除する](#delete-internet)

[アーカイブ関連コマンド](#archive)
* [アーカイブの一覧を見る](#archive-list)
* [アーカイブの情報を見る](#archive-show)
* [アーカイブのFTPアップロード領域を作る](#archive-create)
* [FTPを完了し利用可能な状態にする](#archive-ftp-close)
* [FTP転送を再オープンする](#archive-ftp-open)
* [アーカイブを削除する](#archive-delete)

[ISOイメージ関連コマンド](#cdrom)
* [ISOイメージの一覧を見る](#cdrom-list)
* [ISOイメージの情報を見る](#cdrom-show)
* [ISOイメージのFTPアップロード領域を作る](#cdrom-create)
* [FTPを完了し利用可能な状態にする](#cdrom-ftp-close)
* [FTP転送を再オープンする](#cdrom-ftp-open)
* [ISOイメージを削除する](#cdrom-delete)

[SSH公開鍵関連コマンド](#sshkey)
* [SSH公開鍵を登録する](#sshkey-create)
* [SSH公開鍵を削除する](#sshkey-delete)

[TIPS](#tips)
* [コマンドの途中でタブキーを押すと補完できます](#tips-tab)
* [--csvオプションをつけるとCSV形式で出力します](#tips-csv)
* [--tsvオプションをつけるとTSV形式で出力します](#tips-tsv)
* [--jsonオプションをつけるとJSON形式で出力します](#tips-json)

## <a name="install"></a>インストール＆初期設定

### インストール

こちらをご覧ください。<br>
https://github.com/sakura-internet/node-sacloud/wiki/Installation

### 設定

**次のコマンドでAPIルートを設定します:**
```bash
! 石狩第1ゾーンにアクセスする場合の例
sacloud config --apiRoot="https://secure.sakura.ad.jp/cloud/zone/is1a/api/cloud/1.1/"
```

他のゾーンのAPIルートは、こちらをご覧ください。<br>
http://developer.sakura.ad.jp/cloud/api/1.1/

**次のコマンドでトークンを設定します:**
```bash
sacloud config --accessToken=**** --accessTokenSecret=********
```

**設定状況を確認する時は:**
```bash
sacloud config
```

## <a name="show"></a>表示系コマンド

### <a name="show-server"></a>サーバの一覧を見る

```bash
% sacloud show server
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/server.json?{} -> 200 OK (1/1) ~0.427sec
+--------------+---------------------+--------+---------------------+
| id           | name                | status | created at          |
+--------------+---------------------+--------+---------------------+
| XXXXXXXXXXXX | storage-probe1      | up     | 2012-03-15 01:58:55 |
+--------------+---------------------+--------+---------------------+
| XXXXXXXXXXXX | storage-probe4      | up     | 2012-07-02 11:28:21 |
+--------------+---------------------+--------+---------------------+
```

### <a name="show-server-id"></a>サーバの詳細を見る

```bash
% sacloud show server サーバのID
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/server/112500180749.json?{} -> 200 OK (1/1) ~0.553sec
+------------+-------------------------------------------------+
| id         | XXXXXXXXXXXX                                    |
+------------+-------------------------------------------------+
| zone       | 31001:is1a                                      |
+------------+-------------------------------------------------+
| name       | test-server                                     |
+------------+-------------------------------------------------+
| tags       |                                                 |
+------------+-------------------------------------------------+
| plan       | 1001:プラン/1Core-1GB                           |
+------------+-------------------------------------------------+
| cpu        | 1                                               |
+------------+-------------------------------------------------+
| memory     | 1024MB                                          |
+------------+-------------------------------------------------+
| status     | down                                            |
+------------+-------------------------------------------------+
| hypervisor |                                                 |
+------------+-------------------------------------------------+
| disk       |                                                 |
+------------+-------------------------------------------------+
| interface  | XXXXXXXXXXXX:XX:XX:XX:XX:XX:XX -> XXX.XXX.XX.XX |
+------------+-------------------------------------------------+
| created at | 2013-04-25 14:27:38                             |
+------------+-------------------------------------------------+
```

### <a name="show-disk"></a>ディスクの一覧を見る

```bash
% sacloud show disk
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/disk.json?{} -> 200 OK (1/1) ~0.689sec
+--------------+---------------------+---------------------+
| id           | name                | created at          |
+--------------+---------------------+---------------------+
| XXXXXXXXXXXX | test-disk1          | 2012-03-15 01:58:57 |
+--------------+---------------------+---------------------+
| XXXXXXXXXXXX | test-disk2          | 2012-07-02 11:28:25 |
+--------------+---------------------+---------------------+
```

### <a name="show-disk-id"></a>ディスクの詳細情報を見る

```bash
% sacloud show disk ディスクのID
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/disk/112500180766.json?{} -> 200 OK (1/1) ~0.633sec
+--------------+---------------------+
| id           | XXXXXXXXXXXX        |
+--------------+---------------------+
| name         | test-disk           |
+--------------+---------------------+
| availability | available           |
+--------------+---------------------+
| size         | 20480MB             |
+--------------+---------------------+
| created at   | 2013-04-25 14:34:14 |
+--------------+---------------------+
```

## <a name="create-server-tejun"></a> サーバの作成手順

### <a name="create-server"></a> サーバを作る

```bash
% sacloud create server zone 31001 plan 1001 name test-server

※ 石狩第2ゾーンの場合は 31002 を指定します。sacloud show zone で確認できます。
```

### <a name="create-interface"></a> ネットワークインターフェイスを作る

```bash
% sacloud create interface to server サーバのID
```

### <a name="connect-interface"></a> ネットワークインターフェイスを接続する

* 共有セグメントに接続する場合
```bash
% sacloud connect interface ネットワークインターフェイスのID to switch shared
```

* スイッチやルータ＋スイッチに接続する場合
```bash
% sacloud connect interface ネットワークインターフェイスのID to switch スイッチのID
```

### <a name="create-disk"></a> ディスクを作る

* 空ディスクを作成する
```bash
% sacloud create disk zone 31001 plan 4 size 100 type virtio name ディスク名

※ 石狩第2ゾーンの場合は 31002 を指定します。sacloud show zone で確認できます。
※ planは標準プランが2、SSDプランが4です。
※ sizeはGiB単位で指定します。1TB＝1024、2TB＝2048、4TB＝4096となります。SSDの場合は20,100,250,500のみ指定可能です。
※ typeにideを指定すると、IDE接続も可能です。
```

* アーカイブからディスクにコピーする
```bash
% sacloud copy archive アーカイブのID to disk ディスクのID

※ アーカイブのIDは、 sacloud show archive で確認できます。

% sacloud show disk ディスクのID
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/disk/112500180784.json?{} -> 200 OK (1/1) ~0.404sec
+--------------+-----------------------------------------+
| id           | XXXXXXXXXXXX                            |
+--------------+-----------------------------------------+
| name         | CentOS 6.4 64bit (基本セット)           |
+--------------+-----------------------------------------+
| description  | Copy of `CentOS 6.4 64bit (基本セット)` |
+--------------+-----------------------------------------+
| availability | available                               |
+--------------+-----------------------------------------+
| progress     | 100%                                    |
+--------------+-----------------------------------------+
| size         | 20480MB                                 |
+--------------+-----------------------------------------+
| created at   | 2013-04-25 14:46:50                     |
+--------------+-----------------------------------------+

※ progressが100%になるまで待ちます。
```

### <a name="update-disk"></a> ディスク名とコネクションを変更する

```bash
% sacloud update disk ディスクのID name ディスク名 connection virtio description 説明文

※ connectionにideを指定すると、IDE接続も可能です。
```

### <a name="attach-disk"></a> ディスクをサーバに接続する

```bash
% sacloud attach disk ディスクのID to server サーバのID
```

### <a name="modify-disk"></a> ディスクにホスト名とパスワードとIPアドレスを書き込む

* 共有セグメントに接続している場合
```bash
% sacloud modify disk ディスクのID password パスワード hostname ホスト名 publickey "`cat ~/.ssh/id_dsa.pub`"

※ IPアドレスは自動的に設定されます
※ SSHキーのID指定には現在対応していません
```

* スイッチ(もしくはルータ＋スイッチ)に接続している場合
```bash
% sacloud modify disk ディスクのID password パスワード hostname ホスト名 publickey "`cat ~/.ssh/id_dsa.pub`" ipaddress 192.168.100.100 prefix 24 gateway 192.168.100.254

※ IPアドレスの指定が必要です
※ SSHキーのID指定には現在対応していません
```

### <a name="copy-disk"></a> ディスクのデータを別のディスクにコピーする

```bash
% sacloud copy disk コピー元ディスクのID to disk コピー先ディスクのID

※ コピー先のディスクはあらかじめ作成しておく必要があります
```

## <a name="ops"></a> サーバ操作系コマンド

### <a name="ops-start-server"></a> サーバを起動する

```bash
% sacloud start server サーバのID
```

### <a name="ops-stop-server"></a> サーバを停止する

```bash
% sacloud stop server サーバのID
```

### <a name="insert-cdrom"></a> ISOイメージを挿入する

```bash
% sacloud insert cdrom ISOイメージのID to server サーバID
```

### <a name="eject-cdrom"></a> ISOイメージを排出する

```bash
% sacloud eject cdrom from server サーバID
```

### <a name="set-tags"></a> タグを設定する

```bash
% sacloud update server サーバID tags タグ名
```

## <a name="delete-server-tejun"></a> サーバの削除手順

### <a name="disconnect-interface"></a> ネットワークインターフェイスを切断する

```bash
% sacloud disconnect interface インターフェイスのID from switch
```

### <a name="delete-interface"></a> ネットワークインターフェイスを削除する

```bash
% sacloud delete interface インターフェイスのID
```

### <a name="detach-disk"></a> ディスクをサーバから切断する

```bash
% sacloud detach disk ディスクのID from server
```

### <a name="delete-disk"></a> ディスクを削除する

```bash
% sacloud delete disk ディスクのID
```

### <a name="delete-server"></a> サーバを削除する

```bash
% sacloud delete server サーバのID
```

## <a name="switch"></a> スイッチ関連コマンド

### <a name="switch-list"></a>スイッチの一覧を見る

```bash
% sacloud show switch
+--------------+------------------+---------------------+
| id           | name             | created at          |
+--------------+------------------+---------------------+
| XXXXXXXXXXXX | switch1          | 2012-10-22 10:13:42 |
+--------------+------------------+---------------------+
| XXXXXXXXXXXX | switch2          | 2012-11-05 07:36:42 |
+--------------+------------------+---------------------+
| XXXXXXXXXXXX | switch3          | 2013-03-29 17:17:55 |
+--------------+------------------+---------------------+
| XXXXXXXXXXXX | switch4          | 2013-03-29 17:18:23 |
+--------------+------------------+---------------------+
```

### <a name="create-switch"></a> スイッチを作る

```bash
% sacloud create switch zone 31001 name スイッチ名

※ 石狩第2ゾーンの場合は 31002 を指定します。sacloud show zone で確認できます。
```

### <a name="delete-switch"></a> スイッチを削除する

```bash
sacloud delete switch スイッチのID
```

### <a name="internet-list"></a> ルータ＋スイッチの一覧を見る

```bash
% sacloud show internet
+--------------+-----------------+-----------+---------------------+
| id           | name            | subnet id | created at          |
+--------------+-----------------+-----------+---------------------+
| XXXXXXXXXXXX | test-global     | 9999      | 2013-03-07 05:43:09 |
+--------------+-----------------+-----------+---------------------+
```

### <a name="create-internet"></a> ルータ＋スイッチを作る

```bash
% sacloud create internet zone 31001 prefix 27 bandwidth 500 name 名称

※ 石狩第2ゾーンの場合は 31002 を指定します。sacloud show zone で確認できます。
```

### <a name="delete-internet"></a> ルータ＋スイッチを削除する

```bash
% sacloud delete internet ルータ＋スイッチのID
```

## <a name="archive"></a>アーカイブ関連コマンド

### <a name="archive-list"></a>アーカイブの一覧を見る

```bash
% sacloud show archive
+--------------+----------------------------------------------+---------------------+
| id           | name                                         | created at          |
+--------------+----------------------------------------------+---------------------+
| XXXXXXXXXXXX | CentOS 5.9 64bit (基本セット)                | 2013-03-13 08:38:06 |
+--------------+----------------------------------------------+---------------------+
| XXXXXXXXXXXX | CentOS 6.4 64bit (基本セット)                | 2013-03-14 06:03:19 |
+--------------+----------------------------------------------+---------------------+
```

### <a name="archive-show"></a>アーカイブの情報を見る

```bash
% sacloud show archive アーカイブのID
+--------------+---------------------+
| id           | XXXXXXXXXXXX        |
+--------------+---------------------+
| name         | archive-test        |
+--------------+---------------------+
| availability | uploading           |
+--------------+---------------------+
| size         | 20480MB             |
+--------------+---------------------+
| created at   | 2013-05-24 15:12:00 |
+--------------+---------------------+
```

### <a name="archive-create"></a>アーカイブのFTPアップロード領域を作る

サイズは20(GB)か100(GB)を選択可能です。<br>
※ 石狩第2ゾーンの場合は 31002 を指定します。sacloud show zone で確認できます。

```bash
% sacloud create archive zone 31001 size 20 name archive-test
+---------------+---------------------------+
| id            | XXXXXXXXXXXX              |
+---------------+---------------------------+
| name          | archive-test              |
+---------------+---------------------------+
| availability  | uploading                 |
+---------------+---------------------------+
| size          | 20480MB                   |
+---------------+---------------------------+
| created at    | 2013-05-24 15:12:00       |
+---------------+---------------------------+
| ftp:hostName  | sac-is1a-ssl.sakura.ad.jp |
+---------------+---------------------------+
| ftp:ipAddress | 133.242.31.244            |
+---------------+---------------------------+
| ftp:user      | XXXXXXXXXXXXXXXXXXX       |
+---------------+---------------------------+
| ftp:password  | XXXXXXXXXXXXXXXX          |
+---------------+---------------------------+
```

ここで表示されるユーザ名、パスワードにてFTPログインし、アーカイブをアップロードしてください。

### <a name="archive-ftp-close"></a>FTPを完了し利用可能な状態にする

```bash
% sacloud ftp-close archive アーカイブのID
```

### <a name="archive-ftp-open"></a>FTP転送を再オープンする

```bash
% sacloud ftp-open archive アーカイブのID
+---------------+---------------------------+
| ipaddress     | 133.242.31.244            |
+---------------+---------------------------+
| ftp:hostName  | sac-is1a-ssl.sakura.ad.jp |
+---------------+---------------------------+
| ftp:ipAddress | 133.242.31.244            |
+---------------+---------------------------+
| ftp:user      | XXXXXXXXXXXXXXXXXXX       |
+---------------+---------------------------+
| ftp:password  | XXXXXXXXXXXXXXXX          |
+---------------+---------------------------+
```

### <a name="archive-delete"></a>アーカイブを削除する

```bash
% sacloud delete archive アーカイブのID
```

## <a name="cdrom"></a>ISOイメージ関連コマンド

### <a name="cdrom-list"></a>ISOイメージの一覧を見る

```bash
% sacloud show cdrom
+--------------+------------------------------------------------------+---------------------+
| id           | name                                                 | created at          |
+--------------+------------------------------------------------------+---------------------+
| XXXXXXXXXXXX | CentOS 5.9 32bit                                     | 2012-12-27 08:09:03 |
+--------------+------------------------------------------------------+---------------------+
| XXXXXXXXXXXX | CentOS 5.9 64bit                                     | 2013-01-17 09:19:54 |
+--------------+------------------------------------------------------+---------------------+
```

### <a name="cdrom-show"></a>ISOイメージの情報を見る

```bash
% sacloud show cdrom ISOイメージのID
+--------------+---------------------+
| id           | XXXXXXXXXXXX        |
+--------------+---------------------+
| name         | cdrom-test          |
+--------------+---------------------+
| availability | available           |
+--------------+---------------------+
| size         | 5120MB              |
+--------------+---------------------+
| created at   | 2013-05-24 15:19:03 |
+--------------+---------------------+
```

### <a name="cdrom-create"></a>ISOイメージのFTPアップロード領域を作る

サイズは5(GB)か10(GB)を選択可能です。<br>
※ 石狩第2ゾーンの場合は 31002 を指定します。sacloud show zone で確認できます。

```bash
% sacloud create cdrom zone 31001 size 5 name cdrom-test
+---------------+---------------------------+
| id            | XXXXXXXXXXXX              |
+---------------+---------------------------+
| name          | cdrom-test                |
+---------------+---------------------------+
| availability  | uploading                 |
+---------------+---------------------------+
| size          | 5120MB                    |
+---------------+---------------------------+
| created at    | 2013-05-24 15:19:03       |
+---------------+---------------------------+
| ftp:hostName  | sac-is1a-ssl.sakura.ad.jp |
+---------------+---------------------------+
| ftp:ipAddress | 133.242.31.244            |
+---------------+---------------------------+
| ftp:user      | XXXXXXXXXXXXXXXXX         |
+---------------+---------------------------+
| ftp:password  | XXXXXXXXXXXXXXXX          |
+---------------+---------------------------+
```

ここで表示されるユーザ名、パスワードにてFTPログインし、ISOイメージをアップロードしてください。

### <a name="cdrom-ftp-close"></a>FTPを完了し利用可能な状態にする

```bash
% sacloud ftp-close cdrom ISOイメージのID
```

### <a name="cdrom-ftp-open"></a>FTP転送を再オープンする

```bash
% sacloud ftp-open cdrom ISOイメージのID
+---------------+---------------------------+
| ipaddress     | 133.242.31.244            |
+---------------+---------------------------+
| ftp:hostName  | sac-is1a-ssl.sakura.ad.jp |
+---------------+---------------------------+
| ftp:ipAddress | 133.242.31.244            |
+---------------+---------------------------+
| ftp:user      | XXXXXXXXXXXXXXXXX         |
+---------------+---------------------------+
| ftp:password  | XXXXXXXXXXXXXXXX          |
+---------------+---------------------------+
```

### <a name="cdrom-delete"></a>ISOイメージを削除する

```bash
% sacloud delete cdrom 112500219061
```

## <a name="sshkey"></a>SSH公開鍵関連コマンド

### <a name="sshkey-create"></a>SSH公開鍵を登録する

```bash
% sacloud create sshkey publickey "`cat .ssh/id_dsa.pub`" name user@hostname
```

### <a name="sshkey-delete"></a>SSH公開鍵を削除する

```bash
% sacloud delete sshkey SSH公開鍵のID
```

## <a name="tips"></a> TIPS

### <a name="tips-tab"></a> コマンドの途中でタブキーを押すと補完できます

```bash
% sacloud create server zone 31001 plan ←タブ
1001:プラン/1Core-1GB       32010:プラン/10Core-32GB
12003:プラン/3Core-12GB     4001:プラン/1Core-4GB
12004:プラン/4Core-12GB     4002:プラン/2Core-4GB
・・省略・・

% sacloud create disk zone 31001 plan ←タブ
2:標準プラン  4:SSDプラン
```

### <a name="tips-csv"></a> --csvオプションをつけるとCSV形式で出力します

```bash
% sacloud show disk --csv
id,name,created at
XXXXXXXXXXXX,test-disk1,2012-03-15 01:58:57
XXXXXXXXXXXX,test-disk2,2012-07-02 11:28:25
```

### <a name="tips-tsv"></a> --tsvオプションをつけるとTSV形式で出力します

```bash
% sacloud show disk --tsv
id      name    created at
XXXXXXXXXXXX    test-disk1  2012-03-15 01:58:57
XXXXXXXXXXXX    test-disk2  2012-07-02 11:28:25
```

### <a name="tips-json"></a> --jsonオプションをつけるとJSON形式で出力します

```bash
% sacloud show disk --json
[{
  "requestInfo": {
    "time": 1366868691437,
    "method": "get",
    "url": "https://secure.sakura.ad.jp/cloud/api/cloud/1.0/disk.json?{}",
    "path": "disk"
  },
  "request": {},
  "responseInfo": {
    "time": 1366868692019,
    "latency": 582,
    "length": 45268,
    "serial": "e986df5b199bc35a007ad783d873a494",
    "status": 200,
    "statusText": "OK",
    "type": "resources",
    "key": "disks"
  },
・・省略・・
```

