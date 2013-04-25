## Module

```bash
npm install sacloud
```

## CLI

**Node.js(最新安定版を推奨)の実行環境が既にある場合は次のコマンドでインストールできます(要管理者権限)**
```bash
npm install -g sacloud
```

**Node.jsのインストールから始める場合は下記を参考にしてください**

* [Debian squeeze](#debian-squeeze)
* [Ubuntu 12.04](#ubuntu-1204)
* [CentOS 6.4](#centos-64)
* [CentOS 5.9](#centos-59)
* [Windows](#windows)
* [Mac](#mac)
* [FreeBSD 9.1](#freebsd)

### <a name="debian-squeeze"></a> Debian squeeze

_ユーザーとしてログイン_

**1. 必要な追加パッケージ**
```bash
sudo apt-get install curl git-core
```

**2. Node.js をインストール**

_Naveを使ったインストールの例:_
```bash
git clone git://github.com/isaacs/nave.git ~/.nave
sudo ~/.nave/nave.sh usemain stable
```

**3. sacloud コマンドラインプログラムのインストール**
```bash
sudo npm install -g sacloud
```

### <a name="ubuntu-1204"></a> Ubuntu 12.04

_ユーザーとしてログイン_

**1. 必要な追加パッケージ**
```bash
sudo apt-get install git-core
```

**2. Node.js をインストール**

_Naveを使ったインストールの例:_
```bash
git clone git://github.com/isaacs/nave.git ~/.nave
sudo ~/.nave/nave.sh usemain stable
```

**3. sacloud コマンドラインプログラムのインストール**
```bash
sudo npm install -g sacloud
```

### <a name="centos-64"></a> CentOS 6.4

_ユーザーとしてログイン_

**1. Node.js をインストール**

_Naveを使ったインストールの例:_
```bash
git clone git://github.com/isaacs/nave.git ~/.nave
sudo ~/.nave/nave.sh usemain stable
```

**2. sacloud コマンドラインプログラムのインストール**
```bash
sudo npm install -g sacloud
```

### <a name="centos-59"></a> CentOS 5.9

_rootとしてログイン_

**1. 必要な追加パッケージ**
```bash
yum install git
```

**2. Python 2.7 をインストール**
```bash
wget http://www.python.org/ftp/python/2.7.3/Python-2.7.3.tgz
tar xvzf Python-2.7.3.tgz
cd Python-2.7.3
./configure --enable-shared --prefix=/usr/local/python2.7.3
make && make install
ln -s /usr/local/python2.7.3/lib/libpython2.7.so.1.0 /lib64/
ln -s /usr/local/python2.7.3/bin/python /usr/local/bin/python2.7
```

**3. Node.js をインストール**
```bash
wget http://nodejs.org/dist/node-latest.tar.gz
tar xzvf node-latest.tar.gz && cd `ls -rd node-v*`
python2.7 configure
make install
```

**4. sacloudコマンドラインプログラムのインストール**
```bash
npm install -g sacloud
```

### <a name="windows"></a> Windows

**1. Git をインストール**

1. [ここから](https://code.google.com/p/msysgit/downloads/list?can=3&q=full+installer+official+git&colspec=Filename+Summary+Uploaded+ReleaseDate+Size+DownloadCount) ダウンロードして実行
2. 画面の指示に従ってインストール
3. <u>PATHの設定画面が表示されたら 「Use Git Bash only」 **以外** を選択して次へ</u>

**2. Node.js をインストール**

1. http://nodejs.org/download/ の **Windows Installer** からダウンロードして実行
2. 画面の指示に従ってインストール

**3. sacloudコマンドラインプログラムのインストール**

_PowerShellかコマンドプロンプト上で_
```bash
npm install -g sacloud
```

### <a name="mac"></a> Mac

**1. Git をインストール**

1. http://git-scm.com/download/mac からダウンロードして実行
2. 画面の指示に従ってインストール

**2. Node.js をインストール**

1. http://nodejs.org/download/ の **Macintosh Installer** からダウンロードして実行
2. 画面の指示に従ってインストール

**3. sacloudコマンドラインプログラムのインストール**

_ターミナルで_
```bash
sudo npm install -g sacloud
```

### <a name="freebsd"></a> FreeBSD 9.1

**1. Node.js をインストール**

```bash
cd /usr/ports/www/npm
make install clean
rehash
```

**2. sacloudコマンドをインストール**
```
npm install sacloud
```

***
[[Configuration]] へ進む

