## データ構造

例

```javascript
{
    "id": "0981905821...109581", 
    "uri": "/user/Kikurage",
    "name": "Kikurage", //重複不可
    "description": "自己紹介文",
    "postCount": 30, //投稿数
    "followingCount": 50, //Kikurageがフォローしている人数
    "followedCount": 45, //Kikurageをフォローしている人数
    "reviewCount": 10, //自分がレビューした回数
    "reviewingCount": 10, //レビュー完了待ちの回数
    "reviewedCount": 10, //レビューされた回数
    "icon": "http://~~~~" //アイコン画像のURL
}
```

## GET /user/:name (Public)
ユーザーの取得

### レスポンス
```javascript
{
    "success": {
        "id": "0981905821...109581", 
        "uri": "/user/Kikurage",
        "name": "Kikurage",
        "description": "自己紹介文",
        "postCount": 30,
        "followingCount": 50,
        "followedCount": 45,
        "reviewCount": 10,
        "reviewingCount": 10,
        "reviewedCount": 10,
        "icon": "http://~~~~"
    }
}
```

## GET /user/me (Private)
ログイン済みユーザーの取得

### パラメータ

トークン

```
...
X-token: aisdjfawuoawijefoiajg...aosjoia
...
```

### レスポンス
```javascript
{
    "success": {
        "id": "0981905821...109581", 
        "uri": "/user/Kikurage",
        "name": "Kikurage",
        "description": "自己紹介文",
        "postCount": 30,
        "followingCount": 50,
        "followedCount": 45,
        "reviewCount": 10,
        "reviewingCount": 10,
        "reviewedCount": 10,
        "icon": "http://~~~~"
    }
}
```

## POST /user (Public)
ユーザーの作成

### パラメータ
```javascript
{
    "name": "Kikruage",
    "password": "password"
}
```

## POST /user/:userName/signin (Public)
サインイン

### パラメータ
```javascript
{
    "password": "password"
}
```

### レスポンス

トークンとログインしたユーザー情報

```
...
X-token: aisdjfawuoawijefoiajg...aosjoia
...
```

```javascript
{
    "success": {
        "id": "0981905821...109581", 
        "uri": "/user/Kikurage",
        "name": "Kikurage",
        "description": "",
        "postCount": 0,
        "followingCount": 0,
        "followedCount": 0,
        "reviewCount": 0,
        "reviewingCount": 0,
        "reviewedCount": 0,
        "icon": "http://~~~~"
    }
}
```

## PATCH /user/:name (Private)
ユーザー情報の更新

### パラメータ
トークンと、変更したいパラメータ(description)。ただし,icon以外。

```
...
X-token: aisdjfawuoawijefoiajg...aosjoia
...
```

```javascript
{
    "description": "変更後の説明文"
}
```

### レスポンス

トークンと、更新後のユーザーのデータ

```
...
X-token: aisdjfawuoawijefoiajg...aosjoia
...
```

```javascript
{
    "success": {
        "id": "0981905821...109581", 
        "uri": "/user/Kikurage",
        "name": "Kikurage",
        "description": "変更後の説明文",
        "postCount": 0,
        "followingCount": 0,
        "followedCount": 0,
        "reviewCount": 0,
        "reviewingCount": 0,
        "reviewedCount": 0,
        "icon": "http://~~~~"
    }
}
```

## PATCH /user/:name/icon (Private)

ユーザーアイコンの変更

### パラメータ

トークンと、画像データ(バイナリそのまま)

#### request header

```
...
Content-Type: image/jpeg
X-token: aisdjfawuoawijefoiajg...aosjoia
...
```

#### request body

```
4944 3304 0000 0000 0222 5458 5858 0000
0012 0000 036d 616a 6f72 5f62 7261 6e64
006d 7034 3200 5458 5858 0000 0011 0000
036d 696e 6f72 5f76 6572 7369 6f6e 0030
0054 5858 5800 0000 1c00 0003 636f 6d70
6174 6962 6c65 5f62 7261 6e64 7300 6973
....
```

### レスポンス

トークンと、更新後のユーザーのデータ

```
...
X-token: aisdjfawuoawijefoiajg...aosjoia
...
```

```javascript
{
    "success": {
        "id": "0981905821...109581", 
        "uri": "/user/Kikurage",
        "name": "Kikurage",
        "description": "変更後の説明文",
        "postCount": 0,
        "followingCount": 0,
        "followedCount": 0,
        "reviewCount": 0,
        "reviewingCount": 0,
        "reviewedCount": 0,
        "icon": "http://~~~~"
    }
}
```

## DELETE /user/:name (Private)
ユーザー情報の削除

### パラメータ

トークン

```
...
X-token: aisdjfawuoawijefoiajg...aosjoia
...
```

### レスポンス

成功メッセージ

```javascript
{
    "success": "deleted successfully."
}
```