エントリポイントは `/api/v1`

- [User](https://github.com/HakabaV3/EngineerSNS/wiki/API::User)

|メソッド, URL|説明|
|---|---|
|[GET /user/:name (Public)](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#get-username-public)|ユーザーの取得|
|[GET /user/me (Private)](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#get-userme-private)|ログイン済みユーザーの取得|
|[POST /user (Public)](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#post-user-public)|ユーザーの作成|
|[PATCH /user/:name (Private)](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#patch-username-private)|ユーザー情報の変更|
|[PATCH /user/:name/icon (Private)](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#patch-usernameicon-private)|ユーザーアイコンの変更|
|[DELETE /user/:name (Private)](https://github.com/HakabaV3/EngineerSNS/wiki/API::User#delete-username-private)|ユーザー情報の削除|

- Post
- File
- Comment
- Following
- Favorite
- ReviewRequest
- PullRequest
