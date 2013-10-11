## CLI

### トークンの設定

**次のコマンドでトークンを設定できます:**
```bash
sacloud config --accessToken=**** --accessTokenSecret=********
```

**次のコマンドでAPIルートを設定できます:**
```bash
! 石狩第1ゾーンにアクセスする場合
sacloud config --apiRoot="https://secure.sakura.ad.jp/cloud/zone/is1a/api/cloud/1.1/"

! 石狩第2ゾーンにアクセスする場合
sacloud config --apiRoot="https://secure.sakura.ad.jp/cloud/zone/is1b/api/cloud/1.1/"
```

**設定状況を確認する時は:**
```bash
sacloud config
```
