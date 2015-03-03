エントリポイントは `/api/v1`

## 基本設計

- 各モデルデータは以下のプロパティを持つ

|name|type|description|
|---|---|---|
|id|string|ID。モデル全体でユニークである(例えば、UserとProjectとの間にも、IDは重複しない。)|
|uri|string|モデルを指す絶対URI|

- レスポンスは、`"success"` または `"error"` のプロパティ以下に結果を表すデータを持つ。

```javascript
{
    "success": {
        //結果
    }
}
```

```javascript
{
    "error": "This is error message!"
}
```

## [User](https://github.com/HakabaV3/EngineerSNS/wiki/API::User)

|メソッド|URL|属性|説明|
|---|---|---|---|
|GET|[/user/:name](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#get-username-public)|Public|ユーザーの取得|
|GET|[/user/me](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#get-userme-private)|**Private**|ログイン済みユーザーの取得|
|POST|[/user](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#post-user-public)|Public|ユーザーの作成|
|PATCH|[/user/:name](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#patch-username-private)|**Private**|ユーザー情報の変更|
|PATCH|[/user/:name/icon](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#patch-usernameicon-private)|**Private**|ユーザーアイコンの変更|
|DELETE|[/user/:name](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#delete-username-private)|**Private**|ユーザー情報の削除|

## Post

## File
|メソッド|URL|属性|説明|
|---|---|---|---|
|GET|[/user/:userName/project/:projectName/:path](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#get-userme-private)|Public|ファイルの取得|
|POST|[/user/:userName/project/:projectName/:path](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#post-user-public)|**Private**|ファイルの作成|
|PATCH|[/user/:userName/project/:projectName/:path](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#patch-username-private)|**Private**|ファイルの置換|
|DELETE|[/user/:userName/project/:projectName/:path](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#delete-username-private)|**Private**|ファイルの削除|
## Comment

## Following

## Favorite

## ReviewRequest

## PullRequest
