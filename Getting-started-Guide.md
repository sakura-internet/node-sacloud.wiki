## 目次
[インストール＆初期設定](#install)

[表示系コマンド](#show)
* [サーバの一覧を見る](#show-server)
* [サーバの詳細を見る](#show-server-id)
* [ディスクの一覧を見る](#show-disk)
* [ディスクの詳細情報を見る](#show-disk-id)
* [アーカイブの一覧を見る](#show-archive)
* [ISOイメージの一覧を見る](#show-cdrom)
* [スイッチの一覧を見る](#show-switch)

[サーバの作成手順](#create-server-tejun)
* [サーバを作る](#create-server)
* [ネットワークインターフェイスを作る](#create-interface)
* [ネットワークインターフェイスを接続する](#connect-interface)
* [ディスクを作る](#create-disk)
* [ディスクをサーバに接続する](#attach-disk)
* [ディスクにホスト名とパスワードを書き込む](#modify-disk)

[操作系コマンド](#ops)
* [サーバを起動する](#ops-start-server)
* [サーバを停止する](#ops-stop-server)
* [ISOイメージを挿入する](#insert-cdrom)
* [ISOイメージを排出する](#eject-cdrom)

[サーバの削除手順](#delete-server-tejun)
* [ネットワークインターフェイスを切断する](#disconnect-interface)
* [ネットワークインターフェイスを削除する](#delete-interface)
* [ディスクをサーバから切断する](#detach-disk)
* [ディスクを削除する](#delete-disk)
* [サーバを削除する](#delete-server)

[スイッチ関連コマンド](#switch)
* [スイッチを作る](#create-switch)
* [スイッチを削除する] (#delete-switch)
* [ルータ＋スイッチを作る](#create-internet)
* [ルータ＋スイッチを削除する](#xx)

[TIPS](#tips)
* [コマンドの途中でタブキーを押すと補完できます](#tips-tab)
* [--csvオプションをつけるとCSV形式で出力します](#tips-csv)
* [--tsvオプションをつけるとTSV形式で出力します](#tips-tsv)
* [--jsonオプションをつけるとJSON形式で出力します](#tips-json)

## <a name="install"></a>インストール＆初期設定

### インストール

こちらを見てください。<br>
https://github.com/sakura-internet/node-sacloud/wiki/Installation

### 設定

こちらを見てください。<br>
https://github.com/sakura-internet/node-sacloud/wiki/Configuration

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
| id         | 112500180749                                    |
+------------+-------------------------------------------------+
| zone       | 31001:is1a                                      |
+------------+-------------------------------------------------+
| name       | test-server                                     |
+------------+-------------------------------------------------+
| tags       |                                                 |
+------------+-------------------------------------------------+
| plan       | 1:プラン1                                       |
+------------+-------------------------------------------------+
| cpu        | 1                                               |
+------------+-------------------------------------------------+
| memory     | 2048MB                                          |
+------------+-------------------------------------------------+
| status     | down                                            |
+------------+-------------------------------------------------+
| hypervisor |                                                 |
+------------+-------------------------------------------------+
| disk       |                                                 |
+------------+-------------------------------------------------+
| interface  | 112500180755:9C:A3:BA:27:AF:51 -> 133.242.23.94 |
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
| XXXXXXXXXXXX | storage-probe1      | 2012-03-15 01:58:57 |
+--------------+---------------------+---------------------+
| XXXXXXXXXXXX | storage-probe4      | 2012-07-02 11:28:25 |
+--------------+---------------------+---------------------+
```

### <a name="show-disk-id"></a>ディスクの詳細情報を見る

```bash
% sacloud show disk 112500180766
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/disk/112500180766.json?{} -> 200 OK (1/1) ~0.633sec
+--------------+---------------------+
| id           | 112500180766        |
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

### <a name="show-archive"></a>アーカイブの一覧を見る

```bash
% sacloud show archive
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/archive.json?{} -> 200 OK (1/1) ~0.409sec
+--------------+----------------------------------------------+---------------------+
| id           | name                                         | created at          |
+--------------+----------------------------------------------+---------------------+
| XXXXXXXXXXXX | CentOS 5.9 64bit (基本セット)                | 2013-03-13 08:38:06 |
+--------------+----------------------------------------------+---------------------+
| XXXXXXXXXXXX | CentOS 6.4 64bit (基本セット)                | 2013-03-14 06:03:19 |
+--------------+----------------------------------------------+---------------------+
```

### <a name="show-cdrom"></a>ISOイメージの一覧を見る

```bash
% sacloud show cdrom
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/cdrom.json?{} -> 200 OK (1/1) ~0.246sec
+--------------+------------------------------------------------------+---------------------+
| id           | name                                                 | created at          |
+--------------+------------------------------------------------------+---------------------+
| XXXXXXXXXXXX | CentOS 5.9 32bit                                     | 2012-12-27 08:09:03 |
+--------------+------------------------------------------------------+---------------------+
| XXXXXXXXXXXX | CentOS 5.9 64bit                                     | 2013-01-17 09:19:54 |
+--------------+------------------------------------------------------+---------------------+
```

### <a name="show-switch"></a>スイッチの一覧を見る

```bash
% sacloud show switch
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/switch.json?{} -> 200 OK (1/1) ~0.293sec
+--------------+------------------+---------------------+
| id           | name             | created at          |
+--------------+------------------+---------------------+
| XXXXXXXXXXXX | lb-global        | 2012-10-22 10:13:42 |
+--------------+------------------+---------------------+
| XXXXXXXXXXXX | test1            | 2012-11-05 07:36:42 |
+--------------+------------------+---------------------+
| XXXXXXXXXXXX | michonet-global  | 2013-03-29 17:17:55 |
+--------------+------------------+---------------------+
| XXXXXXXXXXXX | michonet-private | 2013-03-29 17:18:23 |
+--------------+------------------+---------------------+
```

## <a name="create-server-tejun"></a> サーバの作成手順

### <a name="create-server"></a> サーバを作る

```bash
% sacloud create server zone 31001 plan 1 name test-server
POST https://secure.sakura.ad.jp/cloud/api/cloud/1.0/server.json -> 201 Created (1/1) ~1.214sec
+------------+---------------------+
| id         | 112500180749        |
+------------+---------------------+
| zone       | 31001:is1a          |
+------------+---------------------+
| name       | test-server         |
+------------+---------------------+
| tags       |                     |
+------------+---------------------+
| plan       | 1:プラン1           |
+------------+---------------------+
| cpu        | 1                   |
+------------+---------------------+
| memory     | 2048MB              |
+------------+---------------------+
| status     | down                |
+------------+---------------------+
| hypervisor |                     |
+------------+---------------------+
| disk       |                     |
+------------+---------------------+
| interface  |                     |
+------------+---------------------+
| created at | 2013-04-25 14:27:38 |
+------------+---------------------+
```

### <a name="create-interface"></a> ネットワークインターフェイスを作る

```bash
# sacloud create interface to server 112500180749
POST https://secure.sakura.ad.jp/cloud/api/cloud/1.0/interface.json -> 201 Created (1/1) ~1.368sec
+-------------+---------------------+
| id          | 112500180755        |
+-------------+---------------------+
| mac address | 9C:A3:BA:27:AF:51   |
+-------------+---------------------+
| created at  | 2013-04-25 14:28:24 |
+-------------+---------------------+
```

### <a name="connect-interface"></a> ネットワークインターフェイスを接続する

共有セグメントに接続する場合は、以下のようにします。

```bash
% sacloud connect interface 112500180755 to switch shared
PUT https://secure.sakura.ad.jp/cloud/api/cloud/1.0/interface/112500180755/to/switch/shared.json -> 200 OK (1/1) ~1.18sec
+-------------+----------------------------------------+
| id          | 112500180755                           |
+-------------+----------------------------------------+
| mac address | 9C:A3:BA:27:AF:51                      |
+-------------+----------------------------------------+
| ipaddress   | 133.242.23.94                          |
+-------------+----------------------------------------+
| switch      | 112310418095:sac-is1a-rt1-133.242.23.0 |
+-------------+----------------------------------------+
| created at  | 2013-04-25 14:28:24                    |
+-------------+----------------------------------------+
```

スイッチやルータ＋スイッチに接続する場合は、以下のようにします。
```bash
# sacloud connect interface 112500180755 to switch 112500180772
PUT https://secure.sakura.ad.jp/cloud/api/cloud/1.0/interface/112500180755/to/switch/112500180772.json -> 200 OK (1/1) ~0.638sec
+-------------+--------------------------+
| id          | 112500180755             |
+-------------+--------------------------+
| mac address | 9C:A3:BA:27:AF:51        |
+-------------+--------------------------+
| switch      | 112500180772:test-router |
+-------------+--------------------------+
| created at  | 2013-04-25 14:28:24      |
+-------------+--------------------------+
```

### <a name="create-disk"></a> ディスクを作る

```bash
# sacloud copy archive 112500114662 to disk
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/archive/112500114662.json?{} -> 200 OK (1/2) ~0.347sec
+--------------+------------------------------------------------------+
| id           | 112500114662                                         |
+--------------+------------------------------------------------------+
| name         | CentOS 6.4 64bit (基本セット)                        |
+--------------+------------------------------------------------------+
| description  | 以下で入力したパスワードはrootユーザに設定されます。 |
|              | サーバ作成後、rootユーザでログインしてください。     |
+--------------+------------------------------------------------------+
| availability | available                                            |
+--------------+------------------------------------------------------+
| progress     | 100%                                                 |
+--------------+------------------------------------------------------+
| size         | 20480MB                                              |
+--------------+------------------------------------------------------+
| created at   | 2013-03-14 06:03:19                                  |
+--------------+------------------------------------------------------+
POST https://secure.sakura.ad.jp/cloud/api/cloud/1.0/disk.json -> 202 Accepted (2/2) ~3.312sec
+--------------+-----------------------------------------+
| id           | 112500180784                            |
+--------------+-----------------------------------------+
| name         | CentOS 6.4 64bit (基本セット)           |
+--------------+-----------------------------------------+
| description  | Copy of `CentOS 6.4 64bit (基本セット)` |
+--------------+-----------------------------------------+
| availability | migrating                               |
+--------------+-----------------------------------------+
| size         | 20480MB                                 |
+--------------+-----------------------------------------+
| created at   | 2013-04-25 14:46:50                     |
+--------------+-----------------------------------------+

% sacloud show disk 112500180784
GET https://secure.sakura.ad.jp/cloud/api/cloud/1.0/disk/112500180784.json?{} -> 200 OK (1/1) ~0.404sec
+--------------+-----------------------------------------+
| id           | 112500180784                            |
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

空ディスクを作る場合は、以下のようにします。

```bash
# sacloud create disk zone 31001 plan 4 size 100 type virtio name test-disk2
POST https://secure.sakura.ad.jp/cloud/api/cloud/1.0/disk.json -> 201 Created (1/1) ~2.087sec
+--------------+---------------------+
| id           | 112500180843        |
+--------------+---------------------+
| name         | test-disk2          |
+--------------+---------------------+
| availability | available           |
+--------------+---------------------+
| size         | 102400MB            |
+--------------+---------------------+
| created at   | 2013-04-25 15:13:59 |
+--------------+---------------------+
```

### <a name="attach-disk"></a> ディスクをサーバに接続する

```bash
# sacloud attach disk 112500180784 to server 112500180749
PUT https://secure.sakura.ad.jp/cloud/api/cloud/1.0/disk/112500180784/to/server/112500180749.json -> 200 OK (1/1) ~1.63sec
{ success: true, is_ok: true }
```

### <a name="modify-disk"></a> ディスクにホスト名とパスワードを書き込む

```bash
TBD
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

### <a name="create-switch"></a> スイッチを作る

```bash
% sacloud create switch zone 31001 name test-switch
```

### <a name="delete-switch"></a> スイッチを削除する

```bash
sacloud delete switch スイッチのID
```

### <a name="create-internet"></a> ルータ＋スイッチを作る

```bash
% sacloud create internet zone 31001 prefix 27 bandwidth 500 name test-router
```

### <a name="xx"></a> ルータ＋スイッチを削除する

```bash
TBD
```

## <a name="tips"></a> TIPS

### <a name="tips-tab"></a> コマンドの途中でタブキーを押すと補完できます

```bash
% sacloud create server zone 31001 plan ←タブ
104:プラン4-HC   110:プラン10-HC  3:プラン3
105:プラン5-HC   111:プラン11-HC  4:プラン4
106:プラン6-HC   11:プラン11      5:プラン5
・・省略・・
```

### <a name="tips-csv"></a> --csvオプションをつけるとCSV形式で出力します

```bash
% sacloud show disk --csv
id,name,created at
112400118001,storage-probe1,2012-03-15 01:58:57
112400318361,storage-probe4,2012-07-02 11:28:25
```

### <a name="tips-tsv"></a> --tsvオプションをつけるとTSV形式で出力します

```bash
% sacloud show disk --tsv
id      name    created at
112400118001    storage-probe1  2012-03-15 01:58:57
112400318361    storage-probe4  2012-07-02 11:28:25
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

