## GET /auth/me (Private)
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

## POST /auth (Public)
サインイン

### パラメータ
```javascript
{
    "userName": "kikurage",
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

## DELETE /auth (Private)
サインアウト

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
    "success": "OK!"
}
```
