## 目次
[インストール＆初期設定](#install)

[表示系コマンド](#show)
* [サーバの一覧を見る](#show-server)
* [ディスクの一覧を見る](#show-disk)
* [アーカイブの一覧を見る](#show-archive)
* [ISOイメージの一覧を見る](#show-cdrom)
* [スイッチの一覧を見る](#show-switch)

[操作系コマンド](#ops)
* [サーバを起動する](#ops-start-server)
* [サーバを停止する](#ops-stop-server)

[TIPS](#tips)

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

## <a name="ops"></a>操作系コマンド

### <a name="ops-start-server"></a>サーバを起動する

```bash
% sacloud start server サーバのID
```

### <a name="ops-stop-server"></a>サーバを停止する

```bash
% sacloud stop server サーバのID
```

## <a name="create"></a> 作成系コマンド

### <a name="create-server"></a> サーバを作る

```bash
TBD
```
## <a name="tips"></a> TIPS

### コマンドの途中でタブキーを押すと補完できます。

```bash
[user@test ~]# sacloud create server zone 31001 plan ←タブ
104:プラン4-HC   110:プラン10-HC  3:プラン3
105:プラン5-HC   111:プラン11-HC  4:プラン4
106:プラン6-HC   11:プラン11      5:プラン5
107:プラン7-HC   12:プラン12      6:プラン6
108:プラン8-HC   13:プラン13      7:プラン7
109:プラン9-HC   1:プラン1        8:プラン8
10:プラン10      2:プラン2        9:プラン9
```

